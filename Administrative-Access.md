
# Admin Tasks & Accounts

## Making Deployments
## Ansible Tower
## Account in the Production app
## Inviting New Users
## Using the Django Admin
## Using clips

## Adding a new county to the website
1. Add new county fixture in `intake/fixtures/counties.json` 
2. Add new organization fixture in `user_accounts/fixtures/organizations.json` . Make sure `is_live=False` .
3. Edit `project/jinja2.py` if necessary.
4. Reload essential fixtures, `./manage.py load_essential_data` 
5. Review the "Application Questions" spreadsheet, add any new fields to `formation/fields.py` 
6. Add new named `FormSpec` and include in `COUNTY_FORM_SPECS` in `formation/forms.py` 
7. If new fields are added, make sure they will be displayed properly in
   `formation/templates/formation/intake_display.jinja` and in `printing/pdf_form_display.py` 
8. Add mock answers function in `intake/tests/mock_county_forms/__init__.py` 
9. Create new fixtures `./manage.py new_fixtures` 
10. Add created fixtures to `project/fixtures_index.py` 
11. Run tests `make test` 
12. Manually check that you can apply to the new county
13. Manually check that you can login as the new county and see fake applications & that correct fields are shown

## 3rd Party services

### Front
Front is used for general correspondence & customer support, as well as handling applicant
replies to SMS status updates and followup messages. No one needs access to Front unless they are
engaging in direct communications with applicants.
Front charges us based on the number of accounts, so we should limit to only those necessary.
Front has limited auditing and account access controls, and an incomplete security policy. They 
Annie Lo (applicant support contractor) is the primary user of Front. Current administrators include:
- Ben Golder
- Jazmyn
- Jenny MT
- Tiffany Andrews
- Laura Kogler

### Twilio
Twilio is connected to the Front account for sending and receiving SMS messages. We also have
a small app `phone`, which integrates with Twilio to handle incoming Voicemails to our main
phone number.
Twilio is administered by logging in with a CfA-wide account (kept in LastPass)
and then accessing the `Clear My Record` or `Clear My Record (Testing)` subaccounts.

### Mailgun
Mailgun is used for relaying email replies to status updates and for validating emails.
Mailgun is administered with individual accounts (Ben, Mikela, Laura) and recently invited
`infra@codeforamerica.org` in order to switch billing.

### Slack
Slack is used for posting specific types of alerts. Slack is administered by CfA and each
slack account can administer notifications.

### New Relic
New Relic is used to monitor performance. It does not contain PII.
Anyone on the Clear My Record team or contracting with us should be allowed to access it.
It is administered by:
- Lou
- Laura
- Mikela
- John O'Duinn
- infra@codeforamerica.org (Owner)

### Mixpanel
Mixpanel is used to track usage and analytics. It does not contain PII. It is owned by Lou.
Anyone on the Clear My Record team, including contractors, should be able to access it.

### Google Analytics
Google Analytics is used to track acquisition and general analytics. It does not contain PII.
Anyone on the Clear My Record team, including contractors, should be able to access it.
It is administered by Laura, Mikela, Lou, Tiffany, Jenny, and Ben.


### GeckoBoard
GeckoBoard is managed by Code For America (not CMR-specific). Various people have been added
individually. It does not contain PII.

### Namecheap
Namecheap is managed through a central Code for America account. It is only accessed by the infra team.

 
### Optimizely
Optimizely has never been used, but an account was created in anticipation of use.
It is owned by Tiffany.

### Heroku
Heroku apps appear to have permissions added individually to each 
app. infra@codeforamerica.org currently owns `cmr-prod`.

### Github
Github is used for storing our application code and tracking issues.
There is a Clear My Record Github Team, that includes everyone actively involved in
Clear My Record. Mikela, Laura, and Ben are the maintainers of the team.

### Travis
Travis CI is managed through our Github accounts, and thus matches the same permissions and
settings as the github repo.

### Code Climate
Code Climate is managed through our Github accounts, and thus matches the same permissions and
settings as the github repo.

### Requires.io
Requires.io is managed through our Github accounts, and thus matches the same permissions and
settings as the github repo.

### AWS

AWS access is setup using IAM. There are two major levels of access:
`infra` and `developer-specific`, each corresponding to an IAM group
with a set of permissions. `infra` users have full administrative
permissions. `developer-specific` users can read and write specific
resources. Mikela, John, and Laura all have user accounts 
assigned to the `infra` group while Ben is assigned to the
`developer-specific` group.
