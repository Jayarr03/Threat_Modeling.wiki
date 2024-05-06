# Introduction

SaaS applications and systems are everywhere today and yet they continue to exist as a footnote on other threat models. Dedicating time and space to threat modeling SaaS applications will ensure that all relevant threats are considered with appropriate risk mitigation strategies. 

# Questions to consider

What kind of data does this application store, process, or share?
How is this data protected outside of my environment?
What expectations has this vendor provided to my organization for secure implementation?
What plugins are available for this application? What plugins can be added by end users? 
What functions within this application is my team responsible for? 
What security functions am I responsible for configuring? 
Where does this application not meet my risk appetite? Can I request those settings be changed? 

# CWE's In Scope for SaaS

When considering Common Weakness Enumerations (CWEs) for threat modeling a generic Software as a Service (SaaS) application, the focus typically centers around those vulnerabilities that are most pertinent to web applications and cloud environments, given the nature of SaaS platforms. Here are some relevant CWEs to consider:

**CWE-79: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')** - This vulnerability is common in web applications where user input is not properly sanitized, leading to malicious scripts being executed in the browsers of other users.

**CWE-89: SQL Injection** - This occurs when an attacker manipulates a SQL query by injecting malicious input, potentially allowing them to read, modify, or delete data that they should not have access to.

**CWE-20: Improper Input Validation** - This represents the failure to properly validate input that can lead to unauthorized access or denial of service.

**CWE-200: Information Exposure** - This involves the exposure of sensitive information to an actor not explicitly authorized to have access to that information, which is particularly relevant in multi-tenant cloud environments where data isolation is critical.

**CWE-287: Improper Authentication** - This occurs when an application fails to properly authenticate users, potentially allowing attackers to assume the identity of legitimate users.

**CWE-319: Cleartext Transmission of Sensitive Information** - In a cloud environment, ensuring that sensitive data is transmitted securely, using encryption, is vital to prevent interception by unauthorized parties.

**CWE-352: Cross-Site Request Forgery (CSRF)** - This involves an attacker tricking a user into executing actions using their authentication context without their knowledge, a common threat in web applications.

**CWE-918: Server-Side Request Forgery (SSRF)** - This vulnerability allows an attacker to induce the server-side application to make HTTP requests to an arbitrary domain of the attacker's choosing.

Each of these CWEs represents a specific type of risk that could potentially be exploited in a SaaS environment. Notice that several of these are weaknesses that an organization is unable to control as a consumer of the SaaS application! Document which can be mitigated, influenced, or must be accepted. 
