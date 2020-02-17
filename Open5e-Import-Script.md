```go
fmt 	:= import("fmt");
json 	:= import("json");

/*
	Merges Objects
*/

is_complex := func(v) {
  return is_map(v) || is_array(v)
}

merge := func(a, b) {
    for k, v in b {
        if is_undefined(a[k]) {
            a[k] = v
        } else if is_string(a[k]) && is_string(v) && len(v) > len(a[k]) {
            a[k] = v
        } else if !is_complex(a[k]) && is_complex(v) {
            a[k] = v
        } else if is_map(a[k]) && is_map(v) {
            merge(a[k], v)
        } else if is_array(a[k]) && is_array(v) {
            if len(a[k]) == 0 && len(v) > 0 {
                a[k] = v;
            } else if len(a[k]) > 0 && len(v) > 0 {
                if !is_complex(a[k][0]) && !is_complex(v) {
					return
                }
              
                if !is_complex(a[k][0]) && is_complex(v) {
                	a[k] = v;
					return
                }
              	
                for el in v {
                    merge(a[k][0], el)
                }
            }
        }
    }
}

/*
	Fetch Open5e Data by Type
*/

fetchOpen5e := func(name, description, id) {
  tId := CreateTemplateIfNotExist(name, "https://api.open5e.com/" + id + "/", description)
  if is_error(tId) {
      fmt.println("[" + name + "] error: ", tId)
  } else {
      found 	:= 0
      curUrl 	:= "https://api.open5e.com/" + id + "/?format=json" 
      skeleton 	:= {}
    
      for is_string(curUrl) {
          // Get current page
          body := Get(curUrl)
          if is_error(body) {
              fmt.println("[" + name + "] error: ", body)
              break
          }
          page := json.decode(body)
          found += len(page.results)

          fmt.println("[" + name + "] Got page: ", found, " / ", page.count)

          // Collect results
          for v in page.results {
              CreateEntryIfNotExist(tId, v.name, v.slug, json.encode(v))
              merge(skeleton, v)
          }

          curUrl = page.next
      }

      SetSkeletonJSON(tId, json.encode(skeleton))
  }
}

/*
	See list on: https://api.open5e.com/
*/

fetchOpen5e("Basic Weapons", "Basic Weapons from Open5e", "weapons")
fetchOpen5e("Spells", "Spells from Open5e", "spells")
fetchOpen5e("Monsters", "Monsters from Open5e", "monsters")
fetchOpen5e("Magic Items", "Basic Weapons from Open5e", "magicitems")

```

This is a basic script to import categories from Open5e into S&D.