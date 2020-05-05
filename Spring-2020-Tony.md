# Tony Journal

## Week 1
**Monday**: Attempting to analyze Cisco Any Connect VPN Web Client. There are a list of known vulnerabilities: https://cve.mitre.org/cgi-bin/cvekey.cgi?keyword=anyconnect . I am trying to figure out if I am able to identify a particular vulnerability by examining the disassembly and by running the program through a debugger.
I am going to try and work with the Windows version of the tool.
I tried going through several debugging tools to try and understand the control flow of the program and to identify the location of a vulnerbility. The tools I tried were as follows:
Cutter (with r2 and ghidra)
Ida 
WinDbg
x64Dbg
x64Dbg was the easiest to use.
I am now going to try and replicate this bug: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2019-1714

**Tuesday**: Went through Ghidra tutorial and I am now attempting to process the client through Ghidra. I was able to determine where the connect() and disconnect() functionality was implemented. I also set a virtual machine running windows 10 and found an older version of cisco any connect with some known vulnerabilities.


## Week 2
## ...