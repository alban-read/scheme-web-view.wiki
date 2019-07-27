### More examples

## Coloured lines

This rather simple function can truly hammer the web view; and overwhelm it.

It is a good way to test messaging and look for memory leaks etc. 

The art it produces is not (so far) deserving of any prizes.


```Scheme
;;
(web-exec 
 "
 function draw_line ( x, y, x1, y1, w) {
    ctx.translate(0.5, 0.5);
 	ctx.beginPath();
    ctx.moveTo(x, y);
    ctx.lineTo(x1, y1);
    ctx.lineWidth = w; 
    ctx.stroke();
 	ctx.translate(-0.5, -0.5);
 }" "")
;;  
(define draw-line
  (lambda (x y x1 y1 w)
    (let ([cmd (format
                 (string-append "draw_line ( ~s, ~s, ~s, ~s, ~s)")
                	x y x1 y1 w)])
      (web-eval cmd))))

(dotimes
  100
  (web-eval
    "ctx.strokeStyle = '#'+((1<<24)*Math.random()|0).toString(16);")
  (draw-line (random 1000) (random 1000) (random 1000)
    (random 1000) (random 12)))
;;
```