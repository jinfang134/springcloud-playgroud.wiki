Welcome to the springcloud-playgroud wiki!

```mermaid
sequenceDiagram

    autonumber
    Onboarding ->> Notification : sendMail(templateId,talentId,jobId,peId)
    rect rgba(0, 0, 255, .1)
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
    end
    Notification -->> Onboarding: return
```