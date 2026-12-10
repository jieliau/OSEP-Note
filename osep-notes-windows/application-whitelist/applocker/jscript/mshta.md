# MSHTA

To execute HTML application

```html
<html>
<head>
<script language="JScript">
var shell = new ActiveXObject("WScript.Shell");
var res = shell.Run("cmd.exe");
</script>
</head>
<body>
<script language="JScript">
self.close();
</script>
</body>
</html>
```

```bash
C:\Users\vuln\Desktop>mshta C:\Users\vuln\Desktop\test.hta
```
