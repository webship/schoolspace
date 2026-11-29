# School Space tests

The behaviour tests of School Space: Gherkin features run by
[webship-js](https://www.npmjs.com/package/webship-js) (Playwright and Cucumber)
with the Drupal steps of
[@webship-js/drupal-core-steps](https://www.npmjs.com/package/@webship-js/drupal-core-steps)
and [@webship-js/drupal-cms-steps](https://www.npmjs.com/package/@webship-js/drupal-cms-steps).
`cucumber.js` in the project root holds the configuration.

| Folder | What it holds |
| --- | --- |
| `features/` | the features (3 files, 4 scenarios) |
| `step-definitions/` | this project's own steps: the chat panel of the space |
| `recipes/schoolspace_test/` | the test fixtures: the Echo test model of Drupal AI as the chat model |
| `reports/`, `screenshots/`, `videos/` | what a run writes (not committed) |

## From nothing to a green run

### 1. A Drupal CMS site with School Space, in DDEV

```bash
mkdir schoolspace-site && cd schoolspace-site
ddev config --project-type=drupal --docroot=web
ddev start
ddev composer create-project drupal/cms
ddev composer config minimum-stability dev
ddev composer require drupal/schoolspace:1.0.x-dev
ddev drush site:install drupal_cms_installer installer_site_template_form.add_ons=schoolspace --account-name=webmaster -y
```

### 2. The test accounts

The suite logs in as the accounts that `cucumber.js` lists in
`worldParameters.users`, and never creates or deletes an account: the site
build does. One a role of the space, the webmaster, and an account without a
role. Choose the passwords and keep them in your environment only:

```bash
export WEBMASTER_PASS='…' AUTHENTICATED_USER_PASS='…' HEADTEACHER_PASS='…' TEACHER_PASS='…' STUDENT_PASS='…' PARENT_PASS='…'
ddev drush user:password webmaster "$WEBMASTER_PASS"
ddev drush user:create authenticated_user --mail=authenticated_user@example.test --password="$AUTHENTICATED_USER_PASS"
ddev drush user:create headteacher --mail=headteacher@example.test --password="$HEADTEACHER_PASS" && ddev drush user:role:add headteacher headteacher
ddev drush user:create teacher --mail=teacher@example.test --password="$TEACHER_PASS" && ddev drush user:role:add teacher teacher
ddev drush user:create student --mail=student@example.test --password="$STUDENT_PASS" && ddev drush user:role:add student student
ddev drush user:create parent --mail=parent@example.test --password="$PARENT_PASS" && ddev drush user:role:add parent parent
```

Then the test fixtures, so the chat answers without a real AI model (the Echo
provider is in Drupal AI's test modules: set
`$settings['extension_discovery_scan_tests'] = TRUE;` in `settings.php`):

```bash
ddev drush recipe ../recipes/schoolspace/tests/recipes/schoolspace_test -y
```

### 3. Run the suite

With Node.js 24 and Yarn 4 (through Corepack):

```bash
corepack enable
yarn install
npx playwright install chromium
LAUNCH_URL=https://schoolspace-site.ddev.site yarn test
```

CI does the same on a fresh Drupal CMS: see `functional-testing (Drupal CMS)`
in `.gitlab-ci.yml`.
