# CS305

Artemis Financial is a financial consulting company that helps customers manage their finances. They wanted to improve the security of their web application and have a way to verify that information wasn't changed during a transfer.

One thing I did well was identifying and removing an unnecessary dependency. When dealing with customers' financial information, something as simple as an outdated dependency could cause a lot of problems for a company, both financially and legally.

The most helpful part of the assessment was having the original dependency-check report to compare my results to. Otherwise, I wouldn't have known which vulnerabilities were already there.

I added multiple layers of security by implementing HTTPS, generating a self-signed certificate and adding SHA-256 checksum verification. In the future, I would prioritize vulnerabilities based on their severity and how they could affect the business before deciding how to address them.

All three functional tests passed. I also ran another dependency check after refactoring the code. The number of findings dropped from 254 to 248, with no new findings introduced.

I found Java Keytool, Maven, JUnit and OWASP Dependency-Check useful throughout this project. Running a vulnerability scan before making any changes is something I would definitely continue doing.

I would show future employers my refactored code along with the security report. Both demonstrate my ability to identify security issues, make changes and verify that those changes work as intended.

I used ChatGPT to assist with coding, troubleshooting, testing and drafting this reflection.
