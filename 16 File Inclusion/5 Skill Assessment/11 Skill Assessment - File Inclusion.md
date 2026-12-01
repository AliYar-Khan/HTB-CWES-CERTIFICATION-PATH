
---
## Scenario

You have been contracted by `Sumace Consulting Gmbh` to carry out a web application penetration test against their main website. During the kickoff meeting, the CISO mentioned that last year's penetration test resulted in zero findings, however they have added a job application form since then, and so it may be a point of interest.

![Sumace logo, Trusted IT consultants since 1998, services: Identity Access Management, Penetration Testing, ISO27001 Compliance. 'We can do it.' Contact Us button.](https://cdn.services-k8s.prod.aws.htb.systems/content/modules/23/sa/1.png)

**Writeup:** https://medium.com/@0xBlk/skills-assessment-file-inclusion-write-up-d3cf6e40adf1

### Assess the web application and use a variety of techniques to gain remote code execution and find a flag in the / root directory of the file system. Submit the contents of the flag as your answer.

**Answer:** Apply form allow upload php file. Read file was allowed through the image api param `p`. Read the image.php and found the file name was md5 hash of the content. Access the php file we uploaded by double encoding in url encoding:

```
../uploads/fc023fcacb27a7ad72d605c4e300b389.php
```

and passing the `cmd=cat+/*.txt` reveals the flag