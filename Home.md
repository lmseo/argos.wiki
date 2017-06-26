# CoBird Platform Website best practices and workflows

Create best practices/policy for code check in, committing etc.
https://www.wrike.com/workspace.htm#path=inbox&ei=147714853&et=task

## Remote Repository location: [Best Practices](https://github.com/CoBird/best-practices)

### 1. Test Driven Development
    - Unit tests (currently in Java, not mandatory)
    - Integration tests for builds/deploys
    - Purpose of TDD is to prevent codebase/site errors, breakage and keep builds/deploys clean

### 2. System Backup aka "Disaster Recovery Plan"
    - Who currently manages AWS?
    - Is there a systems backup in place?
    - Where are backups and archives stored?
    - Where is all data housed, and how is it backed up?
    - Currently everything hosted on AWS vs a local server structure.

### 3. Process for checking, reviewing, communicating about best practice compliance
    - who is (are) responsible?
    - unit and integration tests can pick up some manual review
    - Pull requests in github can help trigger code review for features before merging to dev, that initiates the >
    - Peer Code reviews
    - Are QA professions in place?
    - This repo acts as single source of truth for guidelines,
        New developers, and current employees can refer here and keep updated
### 4. How to keep Dropbox or other documentation on tasks, site progress central and updated?

### 5. Kiran's expectation:
    - i: define, make available process/best practices
    - ii: define, make available initial game plan
    - iii: focus on deliverables
        -- need this defined - 1. story creation, 2. sprint planning, 3. complete stories 4. release

### 6. Code commits
    - Git feature branching workflow, formatting commits, atomic commits, steps:
        -- [steps and branching guidelines](http://gist.github.com/Rrrapture/21bf517ce730801e14bc281825edb6cd

### 7. Git Feature Branching Workflow
    - merge commits, not rebasing
    - todo: further breakdown or embed here
        -- steps and branching guidelines https://gist.github.com/Rrrapture/21bf517ce730801e14bc281825edb6cd

### 8. Frequency of Commits
    - Commit atomic code on feature and topic branches, push daily to remote feature/topic branch if not ready for merge to dev

### 9. Project/Product Management use and integration with Github
    - Standardize stories (tasks in Wrike) - templates
    - Templates (language, requirements) for bugs
    - Wrike automatic task / story numbering?
    - Wrike & Github hooks integration
        -- [Wrike & GitHub Two-Way Sync](https://www.wrike.com/apps/software-it/github/) - free trial
        -- [Products that integrate with the GitHub platform](https://github.com/integrations/wrike-via-unito)
    - Formatting in Wrike - [markdown support requested] (https://help.wrike.com/hc/en-us/community/posts/115000157409-Code-formatting-in-task-descriptions-and-comments?page=1#community_comment_115000410085)

### 10. Mobile first breakpoints
    - determine / signoff - design/dev
    - In "CSS pixels":
        -- 320px | 480px |768px | 1200px
        -- based on Twitter Bootstrap's xs, sm, md, lg


### 11. Rachelle's BEM-Like methodology: (apply to react / components)
    - flat css
    - block element modifier
    - semantic html
    - singular class names
    - component based, modular code across the stack
    - (Explanation of Rachelle's BEM-Like methodology)[http://rrrapture.com/rachelles-bem-like-methodology-rblm/]


### 12. Documentation for README
    - [Markdown-Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
    - [Sublime Text Github-flavored markdown preview package](https://packagecontrol.io/packages/GitHub%20Flavored%20Markdown%20Preview)


### 13. Code and Repo Style Guide
    - Best practices / policy : Code commits, branching, frequency of commits, tests, timing, what else? File naming? Merge vs rebase. git branching workflow, tickets/stories naming / language
    - Leaning towards tabs, but still deciding vs 4 spaces preferred for indentation. In either way consistent is most important
    - Follow PHP docs Pear best practices
    - Linting for ES6 front end browser compatible, remove trailing white space
    - note on gitignore - users specific ide should ideally be in users
        -- See gitignore comments /links in this repo
        -- Sean volunteered can help a person with user's global git settings
        -- otherwise if it's system wide, logs and such should be in repo's gitignore
        -- example, if you're installing laravel, etc., composer lock we don't want in repo


### 14. Agile - Scrum structure to enable team:
    - daily standups
        -- set time always happens, if you will miss it send in info
        -- (what I did yesterday, what I'm doing today, any blockers)
        -- brief to keep it focused
        -- product owner / scrum master / pm to log needed actions
    - vertical slices
    - dev & ux & design iterate on each other
    - every sprint product (MVP) goes in front of stakeholders/customer
    - sprint start & end Tuesdays or Wednesdays (mid week, lessons fatigue)
    - story pointing - todo: get story poker cards
    - defined person accountable scrum master (proxy), (product owner)
    - scrum master vs project manager vs producer?
    - sprint retrospectives, grooming and planning meetings

    - Minium Viable Product (MVP)
    - vertical slices - add links for resources
    - Demo / working in progress site or product updated for stakeholders and product owners / customers with every sprint (continuous integration principles)
    - Solid, incremental improvements
    - When is done done?

### 15. Continuous integration / code integration / API / services:
    - release versioning - guidelines? todo: reference here
    - master is always stable
    - dev branch is for merging, pre-QA
    - QA branch/site
    - Version release branches?
    - Currently how is deployment handled?


### 16. Onboarding /developer environments:
    - apps/licenses/accounts:
        -- phpstorm
        -- sublime text licenses
        -- sketch
        -- adobe creative suite
        -- office 365
        -- wrike
        -- lucid
        -- dropbox
    - github CoBird (or per specific repo access as needed)

### 17. Browser Matrix
    - IE 10 and above is fine, work from screenshot Kiran sent
    - Last 2 versions of browsers
    - stat counter site - US only?
    - collaborating with designers:
        - Integrity of Design
        - Initial conversations have been productive
        - task for them - guidelines - following up with meeting
        - send them guidelines as needed
        - they share ideas/sketches as needed
        -[Prioritizing Devices: Testing And Responsive Web Design] (https://www.smashingmagazine.com/2014/07/testing-and-responsive-web-design/)
        - focus on CSS pixels for designing and not on device pixel info

### 18. Design Assets
    - Logos, icons and other SVG assets from our [design team](https://www.dropbox.com/sh/20qyo2xaumronz4/AACbinLCy-meM0d84FfX0zrRa?dl=0)
