The following JavaScript code can be run in the console of your browser to extract all waypoints from a wowhead map:

```js
(function() {
  const pins = document.getElementsByClassName("pin")
  var cords = []
  for(i = 0; i < pins.length; i++){
    left = pins[i].style.left
    left = left.replace("%", "")
    right = pins[i].style.top
    right = right.replace("%", "")
    cords.push([left, right])
  }

  var result = "{"
  cords.forEach(c => {
    result += "{" + c[0] + "," + c[1] + "},"
  })
  result += "},"
  return result
})()
```

As an example, running this script for [Icemaw Bear](https://www.wowhead.com/wotlk/npc=29562/icemaw-bear), the result will be:

`{{54,63},{54.6,63.4},{55.6,62},{55.6,63.4},{55.8,64},},`

This can directly be used for spawn locations as [Corrections](https://github.com/Questie/Questie/wiki/Corrections).
