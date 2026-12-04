## 0.18.22 (2026-12-04)

### Bug Fixes
* Fixed a `TypeError` that could happen when you submitted jobs with job attachments, or ran `deadline job download-output`, `download-input` or `deadline manifest`, if the service returned new fields in a queue's job attachment settings. This package now requires `deadline` >= 0.61.0, < 0.62, which includes the fix. (#391)
## 0.18.21 (2026-11-23)

### BREAKING CHANGES
* Python 3.9 is no longer supported because it has reached end of life. Use Python 3.10 or later. (#378)

### Bug Fixes
* Artists who can reach a farm only through a queue or fleet membership now see that farm in the submitter. Before, their farm list was empty. The minimum required `deadline` version is now 0.60.12. (#387)
## 0.18.20 (2026-09-25)

### Bug Fixes
* Nuke adaptor now detects and reports license failures with actionable BYOL/UBL guidance, instead of showing a generic "Nuke encountered an error and was not able to complete initialization actions" message. (#351)
* Console sign-in credentials now work correctly in the Nuke submitter. The minimum `deadline` dependency has been raised to 0.60.4 with the `console` extra, and a loadable `awscrt` is now shipped, fixing authentication failures when using console credentials. (#349)
## 0.18.19 (2026-08-03)

### Features
* Added `NukeSubmitter` class implementing the unified `BaseSubmitter` ABC, providing headless, Qt-free programmatic access to job templates, parameters, and asset references for Nuke render submissions. (#320)
## 0.18.18 (2026-07-15)

### Features
* The submitter now uses the deadline-cloud-v2 conda channel, enabling access to updated Nuke conda packages (including Nuke 17) when submitting jobs. (`e4c9e25`)
## 0.18.17 (2026-07-14)

### Features
* Pre-GUI hooks are now run in the Nuke render submitter. Studios can use hooks sourced from DEADLINE_HOOKS_DIR to pre-populate dialog fields (e.g., job name and description) before the submission dialog opens. (#321)
* Added task chunking support to the Nuke submitter. Users can now configure chunk size to group multiple frames into a single task, reducing per-task overhead. Chunk size defaults to 1 (one frame per task), preserving previous behavior. (#294)
* The submitter now notifies users when a newer version of the submitter is available. (#295)
## 0.18.16 (2026-01-20)

Added support for training CopyCat nodes. Users are now able to select to submit a CopyCat training job. A CopyCat training job will perform CopyCat training on the render farm, rather than on the local system.

### Bug Fixes
* fixed copycat adaptor not working when plugin installed using installer (#288) ([`f7c57f3`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/f7c57f362f245a06068545be00f997d0060bac25))


## 0.18.15 (2026-01-20)


### Features
* add submitter for copycat. (#286) ([`700b6b4`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/700b6b4d44afc404fc21c7ab19128da3ff8e6114))
* add submitter for copycat. ([`700b6b4`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/700b6b4d44afc404fc21c7ab19128da3ff8e6114))
* add copycat job template (#283) ([`dfb0e4c`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/dfb0e4c1cf0f3b2ee03caa9de9fb58d08b34c3bf))
* add copycat job template ([`dfb0e4c`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/dfb0e4c1cf0f3b2ee03caa9de9fb58d08b34c3bf))
* add copycat adaptor script (#281) ([`c292eaa`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/c292eaa1ea96d8a4b356a3ca0453bde47b98219f))
* add adaptor script for copycat ([`c292eaa`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/c292eaa1ea96d8a4b356a3ca0453bde47b98219f))



## 0.18.14 (2025-12-18)


### Features
* add ignorable warning when asset-references parsing fails ([`ab72b21`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/ab72b2141aa373ba9d98d50497af357a1840dd27))

### Bug Fixes
* fix handling of python expressions in fileknob paths, add warning dialog to allow users to bypass asset scanning errors. (#278) ([`ab72b21`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/ab72b2141aa373ba9d98d50497af357a1840dd27))
* Remove unbounded lru_cache (#271) ([`55451d8`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/55451d89425ef0412a9ba3945d223e6a31a87b7c))


## 0.18.13 (2025-08-25)


### Features
* Add Linux E2E testing support (#247) ([`9f4db5a`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/9f4db5aaacc6ad0b11cb6c8d65398db265dedad1))
* Add Linux E2E testing support ([`9f4db5a`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/9f4db5aaacc6ad0b11cb6c8d65398db265dedad1))

### Bug Fixes
* fix behavior of automatic input / output path detection (#254) ([`11fd53b`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/11fd53b2a2e388502d5f224b8a02e9d84fc37af2))
* fix behavior of automatic input / output path detection ([`11fd53b`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/11fd53b2a2e388502d5f224b8a02e9d84fc37af2))

## 0.18.12 (2025-07-19)


### Features
* Added Windows E2E test support and uploaded test assets (#243) ([`1c95deb`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/1c95deba1d6dcf299f9f021f22f5afb7fc1723c6))
* Added Windows E2E test support and uploaded test assets ([`1c95deb`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/1c95deba1d6dcf299f9f021f22f5afb7fc1723c6))
* Add frame range tests, rewrote QCombobox interactions (#238) ([`660379e`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/660379e42607bb50878a57fa9d0c4403a675ac35))
* Add frame range tests, rewrote QCombobox interactions ([`660379e`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/660379e42607bb50878a57fa9d0c4403a675ac35))
* Add OCIO, job attachment tests, and default frame range integration tests (#235) ([`97cd39a`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/97cd39add6f3e78af032781bca4a319beab9637d))
* Added OCIO, job attachment tests, and default frame range integration test ([`97cd39a`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/97cd39add6f3e78af032781bca4a319beab9637d))
* Fixed typo in test_default_frame_range error message ([`97cd39a`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/97cd39add6f3e78af032781bca4a319beab9637d))
* Add Custom Settings and Write Node E2E tests (#229) ([`806da24`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/806da245a8dd833837619444b194ba79c602c05f))
* Add Custom Settings and Write Node E2E tests ([`806da24`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/806da245a8dd833837619444b194ba79c602c05f))

### Bug Fixes
* Correct the build installer command for Nuke in development readme (#245) ([`f60ce1c`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/f60ce1c23fc0ab4d09af1ebcaeef4e0c2fc3e2ca))
* All Views rendering bug to properly render multiple views instead of repeating first view (#244) ([`37c3377`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/37c33773f25b41863147661d5eca84190f650040))
* update override frame range function to correctly trigger frame override text box status (#236) ([`5289d57`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/5289d57da21475dddf91f134cf2340eb73472b18))

## 0.18.11 (2025-07-02)


### Features
* support macOS installer for Nuke by fixing user installation path (#228) ([`9f5f608`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/9f5f608fbd4bdef9de58b979cfcb119a7d873c0f))
* Nuke Submitter E2E Testing: Implemented the basic workflow validation test with Squish GUI tests, API verification, and output validation (#226) ([`cb245fa`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/cb245fae6c10b1cc29cce11fa4096e182c4022e7))
* Squish Initial Commit ([`cb245fa`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/cb245fae6c10b1cc29cce11fa4096e182c4022e7))


## 0.18.10 (2025-05-17)


### Features
* Add support for Nuke 16 (#219) ([`f1fc0a1`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/f1fc0a12bea583688064aff301a1400ab1bb965f))


## 0.18.9 (2025-04-14)


### Features
* **adaptor**: Update Nuke environment variable to NUKE_EXECUTABLE (#178) ([`4af4fff`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/4af4fffa61a170f1dc2e1ea364f4a75ff43d32d4))
* Nuke individual installer setup (#206) ([`f6ce5d7`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/f6ce5d7c6882333557d41db4adc451c9283355c9))

### Bug Fixes
* Add Windows support to GitHub Actions and skip OCIO tests on Win… (#217) ([`2296179`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/229617933bc9dc3e4ba93b249b264b145a81c5b1))
* update test_installer.sh permissions to 755 (#215) ([`5bd1a70`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/5bd1a7000527c7ac080c2ac766a3892ae1e40674))
* Fix individual installer build process (#210) ([`3167647`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/31676473833a41ced78145b5ef95d94f380e616b))
* maintain backward compatibility with NUKE_ADAPTOR_NUKE_EXECUTABLE (#213) ([`eeb1390`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/eeb13906c7923dfe546196dccf2d9326c86d7def))
* update changelog template to use correct element keys (#212) ([`561b825`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/561b825da5494135aa639a2e6068fffe963f7b60))
* add continue on error option to submitter UI (#208) ([`0e1bdb2`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/0e1bdb267079081e643a7a96c8813235b1907d47))
* Update UI labels to use consistent sentence case (#205) ([`8e02246`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/8e02246ec4cb573eb9bd3d3d93cc0153938e54fd))

## 0.18.8 (2024-11-27)

### Bug Fixes
* Revert &#34;fix: Resolve menu.py not found error when installing via pip (#172)&#34; (#175)([`3d3a8e9`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/3d3a8e9b3acc77988c0967744d8031ebb12509c1))



## 0.18.7 (2024-11-21)



### Bug Fixes
* Resolve menu.py not found error when installing via pip (#172) ([`9364964`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/9364964e50b02cda097df3866fa6c7bc755d7878))

## 0.18.6 (2024-10-21)



### Bug Fixes
* Revert &#34;fix: Resolve menu.py not found error when running pip install deadline-cloud-for-nuke -t &lt;folder&gt; (#165)&#34; (#170) ([`71b8c8b`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/71b8c8b762f7f3a1999640a4e6a3d646e575146d))

## 0.18.5 (2024-10-16)


### Features
* Handle different OCIO configs in adapter (#168) ([`5d55675`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/5d55675eab8e17155eb7a5044f9453b473700fb4))
* Added support for including gizmos in job bundle (#162) ([`a0704a3`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/a0704a359d4e83daade6bf41b1b766886384c37d))

### Bug Fixes
* Add OCIO configuration to Job Environments (#166) ([`0eb87cb`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/0eb87cbdb1bf86dff2799b48ba4ef89c70341c21))
* Resolve menu.py not found error when running pip install deadline-cloud-for-nuke -t &lt;folder&gt; (#165) ([`82b7eb2`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/82b7eb2d9f509a09c9974ec237a1031f4782847a))
* Update frame range when write node is selected (#161) ([`e6398c9`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/e6398c919ae7faa099f007ad2195732958ac0f9a))

## 0.18.4 (2024-08-12)



### Bug Fixes
* Update write nodes and views when refeshing the job settings ui (#151) ([`1175cc9`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/1175cc9c4d71bbaeec49d707f40058feb6dba4f9))

## 0.18.3 (2024-05-29)


### Features
* add ability to configure timeouts in submission UI (#143) ([`4535fa0`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/4535fa0a9bbd9a05ca1dd204da70e02f62b7c033))

### Bug Fixes
* include adaptor wheels developer option (#142) ([`0edc735`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/0edc735b2a2f117abddb43d9fc5cfdd013c315f1))

## 0.18.2 (2024-05-01)



### Bug Fixes
* check for movie output regardless of adaptor override (#134) ([`0fda9a7`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/0fda9a75338fa30bbe4125bab503b8a6654e7d4f))

## 0.18.1 (2024-04-02)



### Bug Fixes
* show the correct supported versions (#129) ([`d2e5774`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/d2e577419269cce3d3c5c3db19423682e57a36bc))

## 0.18.0 (2024-04-01)

### BREAKING CHANGES
* public release (#123) ([`515891b`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/515891bec7f82da0e8efaab2e6f94adf1a7289b7))


### Bug Fixes
* include deps with openjd adaptor package (#121) ([`fed5129`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/fed5129a936522b26bc34d955b03f4d6ccf1387a))
* include the adaptor deps in the package (#119) ([`ca51be5`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/ca51be5de62d5de1e5c851ce769473be3dacd17b))
* incorrect package name in create adaptor script (#120) ([`ba2f9f8`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/ba2f9f8a37839c382bb19dfadfb548028022c578))
* set python 3.8 to minimum python version in hatch testing matrix (#123) ([`515891b`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/515891bec7f82da0e8efaab2e6f94adf1a7289b7))

## 0.17.2 (2024-03-26)


### Features
* Improve telemetry for submitter and adaptor (#103) ([`0811e05`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/0811e0500547326ef9b3d369f1aa3211073c5616))

### Bug Fixes
* include deadline-cloud in the adaptor packaging script (#117) ([`9a72baf`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/9a72baff204d2073c35fdede2dc238c2e6515ee0))

## 0.17.1 (2024-03-15)

### Chore
* update deps deadline-cloud 0.40 (#107) ([`6503f29`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/6503f293c9f9ea7be5a513d84dffd4d4f0c2dc5f))


## 0.17.0 (2024-03-08)

### BREAKING CHANGES
* **deps**: update openjd-adaptor-runtime to 0.5 (#100) ([`b01e7f5`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/b01e7f5a2bdcc0b18a39d63737067143b5a126e2))



## 0.16.0 (2024-02-21)

### BREAKING CHANGES
* Create a script to build adaptor package artifacts (#85) ([`0039d36`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/0039d3607caa0a441d8f12cd3dd5687f26fb1c02))


### Bug Fixes
* include description on submission (#89) ([`13b4a56`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/13b4a56a263d55ef1277711bca8e9a01db78a83a))
* prevent menu clash with Deadline10 (#86) ([`d5f3d12`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/d5f3d128b1eed20997959aef6b5f5cb5c9fb0f42))
* use right mode when opening toml file (#83) ([`7097cf3`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/7097cf37ff71ee23bb054348d7a4967c17255c5f))
* libtoml -&gt; tomllib in depsBundle.py (#82) ([`70b3eaf`](https://github.com/aws-deadline/deadline-cloud-for-nuke/commit/70b3eafff63722232d9568ff4d8ad1f6b3a7f58f))

