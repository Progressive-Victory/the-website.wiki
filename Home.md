# PV Website Wiki
- PROD: https://progressivevictory.win/
- DEV: https://dev.progressivevictory.win/

### What The Website Does:
- Communicate the organization's progressive stance and current activities.
- Consolidate links to related external resources such as social media channels.
- Onboard new volunteers into the discord server through a custom intake form flow.
- Manage funding in the form of donations/membership/merchandising (manage member card shipments, for ex).
- Manage PV Member permissions and roles

## Where to Start
- [Developer Guide](https://github.com/Progressive-Victory/the-website/wiki/Developer-Guide)
- [How To Interface w/ External API](https://github.com/Progressive-Victory/the-website/wiki/Interfacing-with-the-External-API)
- [Overview of API Routes](https://github.com/Progressive-Victory/the-website/wiki/API-Routes-Overview)

## Other
- [Changelog](https://github.com/Progressive-Victory/the-website/wiki/2026-Website-Changelog)
- [2026 Dept Goals](https://docs.google.com/document/d/136D4Mt9ZILpK4teZbdts8DHkv_Te2BHEE6iDXpPdJAs/edit?tab=t.0)
- [Known Bugs](https://github.com/Progressive-Victory/the-website/wiki/Known-Bugs)

## System Diagram
<img width="1181" height="438" alt="image" src="https://github.com/user-attachments/assets/3c42cc4d-6513-4a26-96e7-b91145850082" />

<details>
<summary>Diagram Source Code</summary>

```
@startuml
cloud "gcloud" {
    [Discord Bot]
    database "MySQL Database" {
    }
}

cloud "vercel" {
    [Website]
    [API]
}
[User] --> [Website]
[User] --> [Discord Bot]
[Discord] ---> [Discord Bot]
[Website] --> [ActBlue]
[Website] --> [Merch]
[Website] -> [API]
[Website] ..> [Discord]: authentication
[Website] ..> [Boomerang]

[Boomerang] ..> [Website]

[Discord Bot] ---> [API]
[Discord Bot] ---> [Discord]

[ActBlue] ..> [API]

[API] ---> [MySQL Database]: CRUD
[API] ---> [Discord]
[API] --> [Neutrino]

[Neutrino] --> [User]: SMS
[User] -[hidden]-> [Neutrino]
@enduml
```
</details>
Last Updated: Feb 2026

## To Do
- [X] How To Work On This (ref readme setup, pick issue, make branch, make PR, then we will approve and merge or ask you for changes)
- [X] Common Setup Errors
- [ ] Basic ViTest Guide
- [X] Manual Testing Checklist
- [ ] Overview of Intake Flow (discord oauath -> form -> age check -> sms -> join server...what data is saved...how city/state is extracted from ZIP)
- [X] FAQ
- [ ] Changelog
- [ ] Link to DB Schema (will be wiki pages under API)
- [ ] mySQL Database Overview (joops added base recently)