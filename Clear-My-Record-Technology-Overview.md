# Clear My Record Technology Overview

[Clear My Record](https://clearmyrecord.codeforamerica.org) is a web app built in Django that refers applicants to [legal partners](https://clearmyrecord.codeforamerica.org/partners/) who assist with record clearance. The app has two groups of users: **applicants**, who apply for assistance, and **org users**, who give legal services to applicants.


- [Summary of key user interactions](#summary-of-key-user-interactions)
    - [1. How applicants apply](#1-how-applicants-apply)
    - [2. How org users receive new applications](#2-how-org-users-receive-new-applications)
    - [3. How org users can update applicants about their case](#3-how-org-users-can-update-applicants-about-their-case)
    - [4. How Code for America staff follow up with applicants](#4-how-code-for-america-staff-follow-up-with-applicants)
- [Source code, deployments and CI](#source-code-deployments-and-ci)
    - [The github repo](#the-github-repo)
    - [Tests](#tests)
    - [Deployments](#deployments)
    - [Git branches](#git-branches)
    - [Travis & associated CI services](#travis--associated-ci-services)
    - [Static assets](#static-assets)
- [Resources and Services](#resources-and-services)
    - [Databases](#databases)
    - [Communication services](#communication-services)
    - [Task queue](#task-queue)
    - [Monitoring & Analytics services](#monitoring--analytics-services)
- [Things that could be improved](#things-that-could-be-improved)


## Summary of key user interactions

### 1. How applicants apply

To apply, an applicant selects the jurisdictions where they want help. Next, they encounter an input form that combines the data needs of each of the selected jurisdictions. Once submitted, the applicant gets confirmation messages via email or text.

![apply](https://cloud.githubusercontent.com/assets/451510/23481905/1a6a0580-fe82-11e6-8514-20267e548c0c.gif)

### 2. How org users receive new applications

Each morning, an org user receives an email with a link to all the new applications that arrived in the past 24 hours. The org user clicks the link and enters their password. After authenticating, they see a list of the new applications, along with a link to view a PDF version. Most likely, the org user will print the applications and file them in their own case management system.

![bundle](https://cloud.githubusercontent.com/assets/451510/23481907/1a9b3e84-fe82-11e6-87d0-6a7c2495182a.gif)

### 3. How org users can update applicants about their case

To update an applicant about their case, an org user can access a list of all the applications they have received. From any given application, the org user can click a button to update the status of that case. Once clicked, the org user is presented with choices for different case outcomes (for example, "not eligible", "court date scheduled", "granted"), as well as next steps and text input fields. On the next page, these inputs generate a templated message that will be sent to the applicant. The org user may modify this message before sending. Once sent, the notifications are relayed to the applicant and the new status is recorded for that application.

![update](https://cloud.githubusercontent.com/assets/451510/23481906/1a77affa-fe82-11e6-8254-cd3419fbcedc.gif)

### 4. How Code for America staff follow up with applicants

One month after applying, the applicant gets an automated message asking how things are proceeding. If the applicant replies to this by email or text, Code for America staff will handle the communication in Front, recording notes on the case and assisting the applicant if necessary.

## Source code, deployments and CI

### The github repo
Clear My Record's source code lives in a github repo is called [`intake`](https://github.com/codeforamerica/intake). The application uses the [Django web framework](https://www.djangoproject.com/) and is written in [Python 3.5](https://www.python.org/). Github and CI events are logged in the `#clearmyrecord-dev` Slack channel. There is a [`Makefile`](https://github.com/codeforamerica/intake/blob/master/Makefile) that contains key scripts for running tests, deploying, and seeding data.

### Tests
There is an automated test suite in the source code, run with `make test` covering 92% of the code base.

### Deployments
The web application is hosted and served on Heroku. There are three key Heroku apps:
- [`cmr-prod`](https://clearmyrecord.codeforamerica.org/) which is the main production server.
- [`cmr-demo`](https://cmr-demo.herokuapp.com), which serves as a staging server and to showcase functionality to potential partners.
- [`cmr-feature`](http://cmr-feature.herokuapp.com/), which is used to ensure that new features will work in deployment, without interrupting functionality on demo.

### Git branches

There are [two key git branches](https://github.com/codeforamerica/intake/network), `master`, which is frequently deployed to `cmr-demo` and `cmr-prod` on Heroku, and `feature` which is sometimes deployed to `cmr-feature`. `master` should have code that is expected to work in production. `feature` is used for active development. We frequently branch off of `feature` to add functionality.

### Travis & associated CI services

[Travis-CI](https://travis-ci.org/codeforamerica/intake) runs the test suite every time a pull request is opened or updated, and for every commit on `master`. Test coverage results and static analysis results are sent to [Code Climate](https://codeclimate.com/github/codeforamerica/intake). Travis is typically run several times a day.

### Static assets
CSS, Javascript, and other static assets are preprocessed and bundled during local development using [`browserify`](http://browserify.org/) (for JS modularity), [`less`](http://lesscss.org/) (for CSS), and [`gulp`](http://gulpjs.com/) (to process and output bundled assets). The final bundled assets, along with js and less source files, are included in version control. On Heroku, static assets are served by a Python middleware called [WhiteNoise](http://whitenoise.evans.io/en/stable/), which serves files from a designated static asset directory. There is more detailed info about static assets in the [github README](https://github.com/codeforamerica/intake/blob/master/README.md#static-asset-handling).

## Resources and Services

### Databases
In both local development and on all Heroku deployments, PostgreSQL is used for persistence. Each heroku deployment uses its own database. Local and staging databases are populated with seed data that is generated during development, including default login accounts allowing us to check the pages served to different types of users.

### Communication services
- Twilio gives a phone number, (415) 301-6005, that is used for texting, as well as incoming voicemail.
- [Front](https://frontapp.com/) is used to collect email and text communications, both automated and manual, into one interface. Front integrates with Twilio.
- [Sendgrid](https://sendgrid.com/) is used to send transactional emails.
- [Intercom](https://www.intercom.com/) is used to provide chat support to applicants.
- Gmail supplies the email account, clearmyrecord@codeforamerica.org, used for email communications. Google voice is used with this account for outgoing phone calls.

### Task queue
In local development and on Heroku, RabbitMQ and Celery are used to create a task queue for outgoing non-blocking external web requests to Front, and Slack.

### Monitoring & Analytics services

- There is [a stats page](https://clearmyrecord.codeforamerica.org/stats/) used to display some metrics of interest.
    ![stats](https://cloud.githubusercontent.com/assets/451510/23482041/7f269970-fe82-11e6-9217-dbfe1862530a.gif)
- New relic is used to collect information on performance.
- Mixpanel is used to log events that are useful for service funnel tracking.
- Google Analytics is used to tell us where users are coming from
- Heroku's alerts are used to send performance alerts via email.
- Django sends stack traces for any internal 500 server errors to Ben's email.
- A variety of user actions are logged in a slack channel, `cmr-monitoring`, including, new applications, whenever an authenticated user views an application, when notifications are sent to applicants and org users.
    ![screen shot 2017-03-01 at 2 20 25 pm](https://cloud.githubusercontent.com/assets/451510/23484071/3c01aede-fe8a-11e6-9cb3-d7e7471addf3.png)



# Things that could be improved


----

## Short-term priorities

### Applicant accounts
This would solve a lot of problems, such as reducing duplicate applications, allow users to revisit applications as we expand to new jurisdictions, giving them more ownership of the process, better funnnel tracking, allowing them to augment and update their existing applications in a better way. It allows them to receive communications even if they opt out of email or text.

### More robust application history
Including tags, annotations, user communications (replies to followups, questions, additional materials). The app history should be a timestamped storyline of the application's history.

### Flexible data downloads/reports for partners
Our org users often want to download data and summaries for their own administrative use. We do not allow them to do this. We should. They have explicitly requested it multiple times.

### Centralized logging and alerts
Logging and alerts are dispersed across services. We should have centralized logs, as well as a clear set up for who gets alerts in which situations.

### Pipeline review for CI
We manually check `cmr-demo` to see if things are functioning. This should instead be a series of automated health checks, perhaps some acceptance tests, that tell us whether or not the deployment is production-ready.

### Logic-critical use of sessions
We rely on sessions for our multi-page application form. this produces errors regularly which we aren't sure how to handle.

### Static asset bundling and deployment
It feels dirty to include bundled static assets and libraries in our version control. It would be better if static assets were built and deployed without having to pre-bundle them for Heroku.

### The UI
We want to make better use of the styleguide that was created for Get Cal Fresh.

### Better metrics tracking and non-technical access to data that is useful for research.
There is a constant need for insights into applicant statistics, acquisition, and outcomes. It would help everyone for Jenny, Lou, Jazmyn and others to be able to pull this information without having to request it from the developers.


---

## Near-future priorities

### Applicant pre-screening for better quality applications
Letting applicants fill out a smaller set of questions to determine whether they are likely to be eligible before they go through the trouble of applying.

### Automated partner onboarding
Currently, we manually check which questions each new county partner needs, and we go through a series of awkward steps to add them to the database. Ideally, they should be able to add themselves, and it should be automated.

### Move pdf rendering into task queue
PDF editing is time-intensive. It should be done outside of the normal request response cycle.

### Architecture/general refactoring
The code reflects several phases of learning, and therefore has a number of inconsistent architectural arrangements as well as simply modules that are difficult to read and reuse.

### Basic Database query improvements
Our pages are slow. This is not a big problem, and the app is unlikely to reach very high levels of regular use. But we should acheive sub-2 second responses at least 95% percent of the time. Basic cleanup of database queries should be able to acheive this.

---

## Long term ambitions

### Some more automated form of question maintenance
We currently maintain the language and sets of questions required for each county, using the software to combine these atomistic questions into a unified form for each combination of jurisdictions. It would be nice if we didn't have to manually maintain and update these question sets.

### Onboarding for pro-bono attorneys to do ad-hoc clean slate work
Allow attorneys who want to log pro-bono hours to onboard as easily as a new lyft driver and take on incoming applications. This would require onboarding for individuals or orgs, as well as matching between lawyers and applicants.

### A way to handle lawyers who drop the ball
Some partners struggle to handle the incoming applications. It would be nice to have a back up plan for helping these applicants finish the process they already started.

### Guided tour for the pro-se process
Pie in the sky.