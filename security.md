# Overview
软件安全的范畴有
-------------------------

软件安全概述
软件漏洞概述
软件漏洞分析
软件安全开发模型
软件安全需求分析
软件安全设计
软件安全编码
软件安全测试
软件安全部署






网络攻击的一般步骤有
--------------------------------
1. 目标锁定
2. 信息采集

SNMP
TraceRoute
Whois
DNS
Finger
Ping

3. 漏洞分析
用自编或专业的工具做入侵检测

4. 攻击执行

清除自己的访问记录
在目标系统中植入木马
借助目标机器为踏板进行内网

5. 权限提升

6. 目标控制


网络空间实战技术
--------------------------------
社会工程学
密码学
网络嗅探与分析
数据隐写
逆向软件工程
二进制代码分析
系统与应用安全
云服务和大数据安全


Kali Linux
---------------------------------
1. 信息收集
* Nmap: 网络商品扫描和嗅探
* Recon-NG: Web 侦查信息收集框架


2. 扫描类
* Nessus 漏洞扫描程序
* BurpSuite

3. 渗透类
* Subterfuge 中间人攻击框架
* Metasploit 漏洞攻击工具

4. 密码类
* mimiKatz 系统密码破解获取工具
* Hydra: 暴力密码破解工具

5. 无线网络
* aircrack-ng 无线协议破解工具
* Gerix Wifi Cracker 无线网络分析和攻击工具

6. 取证类
* Wireshark 这个地球人都知道
* Maltego 情报搜集工具

# FAQ

## how to encrypt text by gpg
```
$sudo apt-get install -y rng-tools5
$sudo rngd -r /dev/urandom

# 生成一对永不过期的公钥和私钥
sudo gpg --quick-generate-key admin@hebin-robots.com default default never

# 通过公钥来加密文件 ~/.vault.gpg
gpg -e -r admin@hebin-robots.com /home/hebin/echopilot/.vault

# 通过私钥来解密
sudo gpg -d ~/.vault.gpg
```
# Reference
*   OWASP's [XSS (Cross Site Scripting) Prevention Cheat Sheet](https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet)
*   OWASP Guide to Building Secure Web Applications and Web Services, Chapter 8: [Data Validation](https://www.owasp.org/index.php/Data_Validation)
*   OWASP Testing Guide, [Testing_for_Reflected_Cross_site_scripting_(OWASP-DV-001)](https://www.owasp.org/index.php/Testing_for_Reflected_Cross_site_scripting_(OWASP-DV-001))
*   OWASP Testing Guide, [Testing_for_Stored_Cross_site_scripting_(OWASP-DV-002)](https://www.owasp.org/index.php/Testing_for_Stored_Cross_site_scripting_(OWASP-DV-002))
*   OWASP Testing Guide, [Testing_for_DOM-based_Cross_site_scripting_(OWASP-DV-003)](https://www.owasp.org/index.php/Testing_for_DOM-based_Cross_site_scripting_(OWASP-DV-003))
*   OWASP's [How to Build an HTTP Request Validation Engine (J2EE validation using OWASP's Stinger)](https://www.owasp.org/index.php/How_to_Build_an_HTTP_Request_Validation_Engine_for_Your_J2EE_Application)
*   Google Code Best Practice Guide: [http://code.google.com/p/doctype/wiki/ArticlesXSS](http://code.google.com/p/doctype/wiki/ArticlesXSS)
*   The Cross Site Scripting FAQ: [http://www.cgisecurity.com/articles/xss-faq.shtml](http://www.cgisecurity.com/articles/xss-faq.shtml)
*   OWASP [XSS Filter Evasion Cheat Sheet](https://www.owasp.org/index.php/XSS_Filter_Evasion_Cheat_Sheet)
*   CERT Advisory on Malicious HTML Tags: [http://www.cert.org/advisories/CA-2000-02.html](http://www.cert.org/advisories/CA-2000-02.html)
*   CERT “Understanding Malicious Content Mitigation” [http://www.cert.org/tech_tips/malicious_code_mitigation.html](http://www.cert.org/tech_tips/malicious_code_mitigation.html)
*   Understanding the cause and effect of CSS Vulnerabilities: [http://www.technicalinfo.net/papers/CSS.html](http://www.technicalinfo.net/papers/CSS.html)
*   XSSed - Cross-Site Scripting (XSS) Information and Mirror Archive of Vulnerable Websites [http://www.xssed.com](http://www.xssed.com/)
*   XssHelper [XSSHelper](https://wiki.cisco.com/display/CSGSEC/XSSHelper)
