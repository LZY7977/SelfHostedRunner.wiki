<div id="xss-test">
<img src=x onerror=alert(1)>
<svg onload=alert(2)>
<details open ontoggle=alert(3)>test</details>
<a href="javascript:alert(4)">click me</a>
<iframe src="javascript:alert(5)"></iframe>
<math><mtext></mtext><mglyph><svg><mtext><textarea><path id="</textarea><img onerror=alert(6) src=1>"></path></svg></mglyph></math>
</div>