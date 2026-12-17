# Release Information 

- **Version**: 1.0.0 
- **Certified**: No 
- **Publisher**: Fortinet 
- **Compatible Version**: FortiSOAR 7.6.4 and later 

# Overview 

FortiGuard Labs is monitoring the active exploitation of a critical zero-day vulnerability in Microsoft Internet Information Services (IIS), tracked as CVE-2026-105519. The vulnerability could allow unauthenticated attackers to bypass application access restrictions and, under certain configurations, execute remote code on vulnerable servers. 

 The **Outbreak Response - Microsoft IIS Remote Code Execution** solution pack works with the Threat Hunt rules in [Outbreak Response Framework](https://github.com/fortinet-fortisoar/solution-pack-outbreak-response-framework/blob/release/2.0.0/docs/background-information.md#threat-hunt-rules) solution pack to conduct hunts that identify and help investigate potential Indicators of Compromise (IOCs) associated with this vulnerability within operational environments of *FortiSIEM*, *FortiAnalyzer*.

 The [FortiGuard Outbreak Page](https://www.fortiguard.com/outbreak-alert/microsoft-iis-rce) contains information about the outbreak alert **Outbreak Response - Microsoft IIS Remote Code Execution**. 

## Background: 

Organizations operating internet-facing IIS servers should prioritize applying the security update and investigating potentially affected systems.

Depending on the application's configuration, successful exploitation could result in:

1. Bypassing application access restrictions.
2. Unauthorized access to protected application functionality.
3. Exposure of sensitive information or application source code.
4. Denial of service.
5. Remote code execution under certain configurations.

Microsoft has confirmed active exploitation of this vulnerability. Observed activity includes opportunistic scanning, exploitation attempts, and reconnaissance against targeted IIS servers. 

## Announced: 

Microsoft released an emergency out-of-band security update on December 10, 2026, after confirming that the vulnerability was being actively exploited in the wild.
 

## Latest Developments: 

December 12, 2026: Microsoft updated its customer guidance with additional clarification on affected products, patch deployment, server restarts, and Azure WAF mitigations.

December 11, 2026: FortiGuard Labs releases a Threat Signal Report.
https://www.fortiguard.com/threat-signal-report/6713/microsoft-iis-remote-code-execution-zero-day

December 11, 2026: Microsoft published additional technical analysis and defensive guidance covering exploitation, mitigation, and detection.
https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519

December 10, 2026: CISA added CVE-2026-105519 to its Known Exploited Vulnerabilities (KEV) catalog.

December 10, 2026: Canada's Cyber Centre published security alert AL26-031, warning organizations about the vulnerability and recommending immediate patching.
https://www.cyber.gc.ca/en/alerts-advisories/al26-031-vulnerability-impacting-microsoft-internet-information-services-iis-cve-2026-105519 

# Next Steps
 | [Installation](./docs/setup.md#installation) | [Configuration](./docs/setup.md#configuration) | [Usage](./docs/usage.md) | [Contents](./docs/contents.md) | 
 |--------------------------------------------|----------------------------------------------|------------------------|------------------------------|