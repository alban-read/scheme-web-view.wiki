 
### Examples

#### Use Canvas
You could drag and drop this onto the evaluation pane; or copy and paste.

```Scheme
;; example send 10 separate commands to draw the letter M.
(web-exec "ctx.fillStyle = 'green';" "")
(web-exec "ctx.fillRect(0, 0, canvas.width, canvas.height);" "")
(web-exec "ctx.beginPath();" "")
(web-exec "ctx.moveTo(90, 130);" "")
(web-exec "ctx.lineTo(95, 25);" "")
(web-exec "ctx.lineTo(150, 80);" "")
(web-exec "ctx.lineTo(205, 25);" "")
(web-exec "ctx.lineTo(210, 130);" "")
(web-exec "ctx.lineWidth = 15;" "")
(web-exec "ctx.stroke();" "")
(display "finished M")
```

When this executes it triggers one call from the browser; and 10 web calls from scheme back to the browser to draw the letter M.

In this case the letter M was brought to you by Mozilla who used that as an example in their Canvas API.
