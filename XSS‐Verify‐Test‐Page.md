<script>alert('XSS')</script>
<img src=x onerror=alert('XSS2')>
<svg onload=alert('XSS3')>
<a href="javascript:alert('XSS4')">Click for XSS</a>
<div onmouseover="alert('XSS5')">Hover here</div>
<details open ontoggle=alert('XSS9')>toggle test</details>
<h1>Normal heading</h1>
<p>Normal paragraph</p>