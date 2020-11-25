please install [chrome plugin](https://chrome.google.com/webstore/detail/github-%2B-mermaid/goiiopgdnkogdbjmncgedmgpoajilohe/related?hl=en) to view mermaid diagram firstly.
```mermaid
sequenceDiagram

    Onboarding ->> Notification : sendMail(templateId,talentId,jobId,peId)
    
        Notification ->> Talent : getTalent()
        Talent -->> Notification: return
        Notification ->> Onboarding　: getTemplateInfo()
        Onboarding -->> Notification: return
        Notification ->> Master Data : getAgentByEmail(email,code)
        Master Data -->> Notification: data
        Notification ->> Job : getJob(jobId)
        Job -->> Notification: return Job
        activate Job
        Notification ->> Notification: fillSubjectAndBody()
        Notification ->> AWS SES: sendMail(mail)
        AWS SES -->> Notification: return 
   
    Notification -->> Onboarding: return
```