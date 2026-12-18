## 19.7.0 (2026-12-17)

### BREAKING CHANGE (1 change)

While we normally try to not make breaking changes in minor releases, allowing `key` to be referenced as non-sensitive was a potential security issue, so 
we decided to go ahead with this change early. If you need to use `key` in a non-sensitive fashion, you can wrap it in `nonsensitive()`.

- resource/gitlab_pages_domain:  [(requires Terraform >= 1.11 or Tofu >= 1.11) Make base `key` sensitive, and add write-only key argument to gitlab_pages_domain](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/02c7ddf2553b6c9814c22e75550bc681c3434ae3) by @user-cube ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3451))

### FEATURES (17 changes)

- [Enable default API retries on rate limit, based on headers](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/b70b18800b5e89a99a8ba482af9df2a0363f2e7d) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3456))
- resource/gitlab_application_settings:  [Add audit events, virtual registries and search allowlist limits to gitlab_application_settings](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/8889b54c5921cdafd354579f0522f908dc844b03) by @fredfrazao ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3473))
- resource/gitlab_project_push_mirror:  [Add auth_user and auth_password to gitlab_project_push_mirror](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/15ac4dbc8334eacfb2d75c276c65f790a0a431fe) by @user-cube ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3457))
- resource/gitlab_project_service_account_access_token: [(requires Terraform >= 1.10 or Tofu >= 1.10) Add gitlab_project_service_account_access_token ephemeral resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/90bd8403658d986337fb08879ed09b1f27569407) by @user-cube ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3455))
- resource/gitlab_group_service_account_access_token: [(requires Terraform >= 1.10 or Tofu >= 1.10) Add gitlab_group_service_account_access_token ephemeral resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/25eca78c29944a17f2a88f85fdfc2ec20e0596dc) by @user-cube ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3452))
- resource/gitlab_group_deploy_token: [(requires Terraform >= 1.10 or Tofu >= 1.10) Add gitlab_group_deploy_token ephemeral resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/1231470939f023db2e443f0330f40ad6cf150f30) by @user-cube ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3450))
- resource/gitlab_project_deploy_token: [(requires Terraform >= 1.10 or Tofu >= 1.10) Add gitlab_project_deploy_token ephemeral resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/bbb04e6b03ab12384ce4bb9d842c34e88658e804) by @user-cube ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3449))
- resource/gitlab_system_hook:  [(requires Terraform >= 1.11 or Tofu >= 1.11) Add write-only token arguments to gitlab_system_hook](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d0b4d7f515e50f950afdda3c3a4b789401c7bc3c) by @user-cube ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3447))
- resource/gitlab_project_fine_grained_token_scope, resource/gitlab_project_job_token_scope, resource/gitlab_project_job_token_scopes:  [feat: Add gitlab_project_fine_grained_token_scope resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/81783d09c09e91b8c744dd79cd22e6adc7eb094b) by @cris7 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3436))
- resource/gitlab_group_access_token: [(requires Terraform >= 1.10 or Tofu >= 1.10) Add gitlab_group_access_token ephemeral resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d782fc492b3f3c8856e02e2e8ea7015c979c5fd9) by @user-cube ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3419))
- resource/gitlab_member_role:  [Add archive subgroup enum](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/587ddb28d21097c76637e2bea9a8288209a542ce) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3415))
- resource/gitlab_group_hook, resource/gitlab_project_hook:  [(requires Terraform >= 1.11 or Tofu >= 1.11) Add write-only token arguments to gitlab_group_hook](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/0890fceb71088facd6f1165a3ca9cbd6431d44be) by @user-cube ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3406))
- resource/gitlab_project_work_item_saved_view:  [feat: add gitlab_project_work_item_saved_view resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d59e224311da272101d0cfe0520289f9f2a3e46b) by @gkepas ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3396))
- resource/gitlab_project_integration_packagist:  [feat: add gitlab_project_integration_packagist resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/2adeafe4f26876e17eb9c9c17f2c6f3a0191707e) by @uluzox ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3389))
- resource/gitlab_group_issue_board, resource/gitlab_project_issue_board:  [feat: allow configuring issue board lists based on status](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/e78f8a0422d7643ea8592a35f0207b6efd033a66) by @ziegenberg ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3361))
- resource/gitlab_project_security_attribute, resource/gitlab_security_attribute, resource/gitlab_security_attribute_category:  [Add gitlab_security_attribute_category, gitlab_security_attribute, and...](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/dae9dd3bee6f2a65a6a56bc99715811330d7180d) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3249))
- data/gitlab_subscription_budget_caps, resource/gitlab_subscription_budget_cap, resource/gitlab_subscription_budget_cap_user_override:  [feat: add subscription budget cap resources and data source](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/dc9da4eea3378c70ffa607815528e1419be09762) by @gkepas ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3381))

### BUG FIXES (7 changes)

- resource/gitlab_project_pull_mirror, resource/gitlab_project_push_mirror:  [Import the url of gitlab_project_pull_mirror and gitlab_project_push_mirror without a replacement](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/257190a49e58a1967113c4c7bc580195f3ed3472) by @timofurrer ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3468))
- resource/gitlab_group_integration_mattermost:  [fix(group_integration_mattermost): propagate API error diagnostics in Create and Update](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/6231c086f6e5d01f6494a4bf87b74d2ee63520a1) by @hardikkaurani1 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3454))
- resource/gitlab_group_service_account_access_token, resource/gitlab_project_service_account_access_token:  [fix: prevent crash when service account token rotation_configuration is unknown](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/eb143b930aa5e86e245a533d8e1a4977b7ad7140) by @gkepas ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3420))
- resource/gitlab_member_role:  [Set group_path when importing a gitlab_member_role on GitLab.com](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/3008db72efd76b350f4a719c1df71f1e75d5ad37) by @stephanpleio ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3401))
- resource/gitlab_application_settings, resource/gitlab_group_security_policy_attachment, resource/gitlab_pipeline_schedule, resource/gitlab_project_job_token_scopes, resource/gitlab_project_merge_request_note, resource/gitlab_project_security_policy_attachment:  [Ask for instance-wide facts once per provider](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/3ac6af28eaaf60026c37fce5cd085ba2caf75ca8) by @kurtkuehnert ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3395))
- data/gitlab_projects: [Deduplicate project compliance frameworks to prevent duplicate set elements](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/5b5469548458b2656cf828257ba7dbb4e0e385ca) by @mspg1456 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3423))
- data/gitlab_pipeline_schedule, data/gitlab_pipeline_schedules:  [fix(pipeline_schedule): handle nil timestamps in pipeline schedule data sources](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/3c4fc099bbe917054eedf3cc281dea65fdaef0e5) by @hardikkaurani1 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3458))

## 19.6.0 (2026-11-19)

### FEATURES (15 changes)

- resource/gitlab_project_hook:  [(requires Terraform >= 1.11 or Tofu >= 1.11) Add write-only token arguments to gitlab_project_hook](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/9be126ada1223dfbe66381c00437bf4ae1e8366c) by @user-cube ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3405))
- resource/gitlab_project:  [Add support for enabling sast/secret false positive detection and sast remediation](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/c5c8d9be7a17599714c7058e7ae91621bb1c37c9) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3400))
- resource/gitlab_group:  [feat: Add Git protocol, experiment and math settings to gitlab_group](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/0b9ce4cce1ec7ffcd5e1c2e89efaaa99a865d4d5) by @cris7 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3397))
- [(requires Terraform >= 1.10 or Tofu >= 1.10) Add gitlab_project_access_token ephemeral resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/103b18f4e2b0f4a2a7dbdf2906a9ce0e63a5453c) by @user-cube ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3393))
- resource/gitlab_member_role:  [Add missing custom role permissions](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/9439539464e2d7d0efe2d8830bf77136a04afb18) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3374))
- resource/gitlab_project_variable:  [(requires Terraform >= 1.11 or Tofu >= 1.11) Add write-only values for project variables](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/2977c9cb52184c99b5603a5ff47e8761137a1a80) by @ebarault ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3368))
- [(requires Terraform >= 1.10 or Tofu >= 1.10) Add gitlab_personal_access_token ephemeral resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/0415e030b9dd1a7b92cc6e58888ab447b66be982) by @user-cube ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3363))
- resource/gitlab_value_stream_analytics:  [Accept MERGE_REQUEST_LAST_APPROVED_AT and PLAN_STAGE_START stage events](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/56df373f76bed74e5d49f783435f88e00a4f7bf3) by @andunn ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3352))
- data/gitlab_project, data/gitlab_projects, resource/gitlab_project:  [Add merge_train_enforcement to gitlab_project](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/22142d36f05b4f40dcf8ad673e0f860e8932f103) by @jeremad ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3351))
- resource/gitlab_group:  [feat: Add Duo settings to gitlab_group resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/8341abb0626a1016c6c57e8e03fa2b8a80fa2116) by @HamzaHassanain ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3322))
- resource/gitlab_application_settings:  [Add rate limit and request limit settings to gitlab_application_settings](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/1bcbce7a8f00670463561f97a687392b6ff0cd6e) by @fredfrazao ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3319))
- resource/gitlab_project:  [Add service_desk_enabled to resource gitlab_project](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/b3d7e98bfc7333fe0348630c1d2e2f719bcb5de3) by @j0057 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3286))
- resource/gitlab_repository_file, resource/gitlab_repository_files:  [Add gitlab_repository_files resource for atomic multi-file commits](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/506b21b115aeaba05708ed78b04e9c1a16cbf9ed) by @tr33squid ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3279))
- data/gitlab_instance_service_account, resource/gitlab_instance_service_account:  [Add is_external to gitlab_instance_service_account](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/182d7bc0f2e65bee113226ea1dd52f229c86037f) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3248))
- resource/gitlab_group_application:  [Add gitlab_group_application resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/a3ef5392748894ddee66ab89b0b1ca7be82dcdf3) by @miguel.sacristan1 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3236))

### BUG FIXES (19 changes)

- data/gitlab_group_service_account_access_tokens:  [Fix group service account endpoint to use service account api and not user api](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/74e4e5fd6bff53ae360c671877d1095be9c7872d) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3411))
- [Add extra patterns for masking sensitive content in debug logs](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/15315b20613f5c3fa5c570b1b6c942b41ae5f852) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3398))
- resource/gitlab_release:  [Fix gitlab_release without ref and when deleted outside of Terraform](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/9cd1be960a2ce30512c39bccc597d3fc78de5fee) by @jmrp ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3384))
- resource/gitlab_group_ldap_link:  [Parse gitlab_group_ldap_link IDs whose filter or CN contains a colon](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/8c2962f8ab8c8d46731e149a24ceb6ececb1364b) by @jmrp ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3383))
- resource/gitlab_project_variable:  [Write a plain environment scope in the gitlab_project_variable state upgrade](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/280edd1fcbccb915690e318fadfa9163fe0e575b) by @jmrp ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3382))
- resource/gitlab_project:  [fix: skip archive call on destroy when gitlab_project is already archived](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/fab28b5f2cdc0103e3bd352cc4a061852e0130f3) by @gkepas ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3376))
- resource/gitlab_project:  [Allow projects to be unarchived following GitLab auth changes in 19.6](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/1adeb9244af7bbd356362d51e966548ecdc16729) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3371))
- data/gitlab_pipeline_schedules:  [Read every page of the gitlab_pipeline_schedules data source](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/29de75d5d93a6c95b05b40b328d5fd2921e74676) by @jmrp ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3364))
- data/gitlab_group_label, data/gitlab_project_label, resource/gitlab_group_label, resource/gitlab_project_label:  [Revert workaround for label API bug in 19.2](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/edd5aaf62ffc1f820885a9be1adcfbd5cb700702) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3349))
- resource/gitlab_group_dependency_proxy:  [Fix the unknown secret and credential escaping in gitlab_group_dependency_proxy](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/c1619c3d14f88c7b848e4f9cf80c0649a60be195) by @jmrp ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3348))
- resource/gitlab_pipeline_trigger:  [Fix the schema version 0 state upgrade of gitlab_pipeline_trigger](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/b2290b2788f1841e04dbaf88487acb966adf7a53) by @jmrp ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3344))
- resource/gitlab_project_service_account_access_token:  [Fix project service account access token destroy without expiry for non-admin tokens](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/14dbf9d4512a10dc4e57119bf186ff21b0e08241) by @hrlpavan ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3340))
- resource/gitlab_group:  [Align gitlab_group name validation with the GitLab regex](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/c8042eb43e4ba4e5e1cef655197f65a1e96dc387) by @fredfrazao ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3339))
- resource/gitlab_project_membership:  [Handle absent project membership during destroy](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/906d263ca89451bf105cca116e03a1050a3e49ee) by @mikewushuwen ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3335))
- resource/gitlab_group:  [Send gitlab_group push rules set to false, 0 or an empty string on creation](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/a5e7935046c5378cc8cf974720a35c2206d9b742) by @jmrp ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3333))
- resource/gitlab_project:  [fix: Use default_branch_protection_defaults to decide on protection wait](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/f08325a35b07029fd162eff8d253bce12b45838f) by @HamzaHassanain ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3323))
- data/gitlab_system_hooks:  [Read every page of system hooks in the gitlab_system_hooks data source](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/987b2a76a4f4e6c3b03d4a9148cc72b6122bfc8c) by @jmrp ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3321))
- resource/gitlab_user_runner:  [Ensure gitlab_user_runner can identify the owning project](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/71b2b0c04878a10fdaaa3b8bdde3a66551860973) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3314))
- resource/gitlab_project_pull_mirror:  [Pull mirror rejects mirror_branch_regex when updating in place passing false](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d9991a675d7596a24279395d1abc8d5a9c428438) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3313))


## 19.5.0 (2026-10-15)

### FEATURES (4 changes)

- resource/gitlab_application_settings:  [Add allow_all_integrations and allowed_integrations settings](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/bc6d2ee2ffc5fb70fc2119d9a0d10b50bac6dfc1) by @fredfrazao ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3297))
- data/gitlab_compliance_framework_templates:  [Add new data source for compliance framework templates](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/3a4f780420216bca2e8bc2d46598558a00276dc9) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3288))
- resource/gitlab_project_container_scanning:  [feat: Support SetContainerScanningForRegistry](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/fe45bd2ce87bd66f97b7da14ec786fdc169d1bdd) by @gkepas ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3282))
- resource/gitlab_project:  [Add automatic_rebase_enabled to gitlab_project](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/c138532d6d96299885319c5710bf64ca25df2ad3) by @anton.kuligin ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3254))

### BUG FIXES (9 changes)

- resource/gitlab_group, resource/gitlab_project:  [Try to more gracefully handle group deletions](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/0deee0126e9d645d7122bf51008fe3cbbfd4bbe1) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3302))
- resource/gitlab_project_integration_datadog, resource/gitlab_project_integration_harbor, resource/gitlab_project_integration_jenkins:  [Remove the Datadog, Jenkins and Harbor project integrations from state on 404](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/4f34b33b1864cae5d65597ac1175dfdd42d64f7f) by @jmrp ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3334))
- data/gitlab_project_merge_requests:  [Read every page of merge requests in the gitlab_project_merge_requests data source](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/8b45590db2bb8b03445784ec80101788d8664d8c) by @jmrp ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3332))
- resource/gitlab_project_pull_mirror:  [fix: Update project pull mirror to not pull `protected_branches` or `branch_regex` from state when not set](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/76927d369e2ab287715747199194384ed66516cd) by @gkepas ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3312))
- resource/gitlab_repository_file:  [fix: use a list of refresh error msgs on repository_file](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/80638f1e5700e1a54746d1534e02c8a5bae89201) by @gkepas ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3296))
- [chore: install acc tests external providers from a mirror](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/6cbee813425e5be102ea6f402c47a49a2ccbd605) by @gkepas ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3292))
- resource/gitlab_project:  [Strip v query param from gitlab_project.avatar_url](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/47206ef59b5d897721e2805e90bc23da94d8edc5) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3291))
- resource/gitlab_group_integration_datadog, resource/gitlab_group_variable, resource/gitlab_project_variable:  [fix: don't send masked on update for hidden project/group variables](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/cf733c5beb3aa7eafe26814c44bc15eb41f35dcc) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3283))
- resource/gitlab_group_access_token, resource/gitlab_group_service_account_access_token, resource/gitlab_personal_access_token, resource/gitlab_project_access_token, resource/gitlab_project_service_account_access_token:  [Mark active and revoked unknown when a token rotates](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/1eb347676328ff82b67d039b760ec6be52721692) by @sjestonsingh ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3274))

## 19.4.1 (2026-10-02)

NOTE: This release is primarily targeted at downgrading the Go version of the provider, which normally users don't need to be aware of.
This is because of a newly introduced change in Go 1.27 changing the `ClientHello` packet length for SSL handshakes. If you've
experienced issues with SSL handshakes in the 19.4.0 provider this release should resolve the issue, HOWEVER you should investigate
which part of your network is causing the SSL handshake issues since the Go 1.27 version update _will_ be consumed in a later version (at the latest in 19.10 because of Go maintenance policies).

### FEATURES (2 changes)

- resource/gitlab_project:  [Deprecate gitlab_project.push_rules](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/7e681f68a86d067e049b0c2d17a16a8a99e7df18) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3295))
- data/gitlab_group_service_account, resource/gitlab_group_service_account:  [Use the single group service account GET endpoint](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/c58a55fc87fd298a72a9e3e46a25e706996a47cd) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3293))

### BUG FIXES (4 changes)

- [Downgrade Go to 1.26.5 to address tldr window issues](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/260fe95ba4ff00d27bdf07d302c460e4551908ea) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3305))
- resource/gitlab_pipeline_schedule:  [Validate full git refs provided for gitlab_pipeline_schedule](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/6aecd4b0e85aa2d1d7c2e0d10cbdc34ffdb6c2eb) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3294))
- resource/gitlab_group:  [Allow configuring the "Delete" timeout](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/e5f2c1c468273e917ba65115457195fb5e9a4cd5) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3285))
- resource/gitlab_group_service_account_access_token:  [Allow destroy of group service account tokens without expiry with non-admin user](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/3f92d7e31891300098eca94371b1e45b6ba3cb99) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3275))

## 19.4.0 (2026-09-17)

### FEATURES (3 changes)

- resource/gitlab_compliance_framework, resource/gitlab_compliance_framework_from_template, resource/gitlab_compliance_requirement:  [Add new gitlab_compliance_framework_from_template resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/55c06fcdee7a3c2971c96d2fc5c8b2a4e5c10d8d) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3258))
- resource/gitlab_group_integration_datadog:  [Add datadog group integration resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/f976c98c2de5c600b5891a22828aff328cb6aa47) by @gkepas ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3215))
- resource/gitlab_project_approval_rules:  [Add gitlab_project_approval_rules resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/58952b1764e5a4c0b8ad0024d061d6137f1b404f) by @r.baradari ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3200))

### BUG FIXES (7 changes)

- resource/gitlab_user_runner:  [Read project_id back for project runners in gitlab_user_runner](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/c0aaa8d79a60805ce1360c0f2cae5316d8569c4e) by @sjestonsingh ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3273))
- resource/gitlab_member_role:  [Correct gitlab_member_role permission for security AI workflow](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/af187aa61bf13e20b21bc7c12f82e08a908d867f) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3272))
- resource/gitlab_member_role:  [fix a bug where improper permission enumerations caused `gitlab_member_role` to fail](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/8573e073866fd941e1e8d58e76783b5553753f6b) by @sjestonsingh ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3266))
- resource/gitlab_pipeline_schedule:  [fix: preserve explicitly empty inputs set on gitlab_pipeline_schedule](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/4cfcb18ae83982c227bf70a5dfb3033c7ad6bed0) by @aging1 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3264))
- [Improve confusing error during provider authentication](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/f61afce5759b7357a2a9875dd4b94410b1d2ea17) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3261))
- resource/gitlab_project_approval_rule:  [Migrate resource gitlab_project_approval_rule](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/2a7b6ddbef11c8c511e7582970519c78e498702b) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3260))
- resource/gitlab_project, resource/gitlab_group:  [Fixed a bug where transferring projects or groups could cause a subsequent plan operation error due to the wrong namespace being read into state]() by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3284))

## 19.3.0 (2026-08-20)

### FEATURES (12 changes)

- data/gitlab_group_service_account_access_tokens, resource/gitlab_group_service_account_access_token:  [Add description to gitlab_group_service_account_access_token](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/15668025495152c3886390e30a2c057f8072931e) by @nicolas.boussuge.fintech ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3232))
- resource/gitlab_application_settings:  [Add `max_yaml_*` settings to `gitlab_application_settings` resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/b79989b8870e9068be3f380ce337213ead126274) by @mvandenburgh ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3231))
- data/gitlab_project, data/gitlab_projects, resource/gitlab_project:  [Add mr_default_title_template to projects](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/4ff36248f586ac515392419443eda037a1123677) by @gkepas ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3214))
- data/gitlab_project, data/gitlab_projects, resource/gitlab_project:  [Add reviewer_assignment_strategy to projects](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/2da2a82d98b534db2fd61f0a62e6f712a7adcf1b) by @gkepas ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3213))
- resource/gitlab_group_integration_jira:  [Add group resource for jira issue integration](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/8264d5595979043a9f88644f805b0a76ac7ea6fe) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3212))
- resource/gitlab_project_feature_flag, resource/gitlab_project_feature_flag_user_list:  [Add support for feature flags](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/ff6be514705c48f893194b363683c5e140607b05) by @rantoniuk ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3209))
- resource/gitlab_project_service_account_access_token:  [Add project service account access token](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/1353eae08183d711a5cc6eb856194d2db5f2fac4) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3208))
- data/gitlab_group, data/gitlab_groups, resource/gitlab_group:  [Adds crm to gitlab group](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/ff91f499d8305b707e615bf3da742efca1e23bed) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3184))
- resource/gitlab_group_dependency_proxy_image_ttl_policy:  [Add group_dependency_proxy_image_ttl resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/3533b83f2dd4b4989b40a8d97c7e6e22b3e95bfd) by @gkepas ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3180))
- resource/gitlab_compliance_requirement:  [Add new gitlab_compliance_requirement resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/1a01796ea3d56339a5d3d51c48859b4fb23f646f) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3178))
- resource/gitlab_project, resource/gitlab_project_security_settings:  [Add gitlab_project_security_settings resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/8080873399db019038bdfb2aae257e8ef0f56754) by @gkepas ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3167))
- resource/gitlab_user:  [Add is_auditor flag to gitlab_user](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/f5139d25d86c465273d14b486f10bc29ff536481) by @gkepas ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3163))

### BUG FIXES (7 changes)

- resource/gitlab_project:  [fix: handle panic when waiting for default branch protection](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/79e5fc8fa31ef096f0a37b2402f5047f82c72ef9) by @gkepas ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3235))
- data/gitlab_group_service_account, data/gitlab_project_service_account, resource/gitlab_group_service_account, resource/gitlab_project_service_account:  [fix: read the service account email from the service accounts API](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/364b405dba696a91aa11ba4c7cc06bb8d73e237a) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3234))
- resource/gitlab_group_service_account_access_token:  [Fall back to group-scoped revoke for group service account access token delete](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/22fb92c1656c86bbed403766c0925dd852877446) by @nicolas.boussuge.fintech ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3223))
- [fix: prevent panic on nil Response in AugmentVariableClientError](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/dc59bec8a9e79dde100abf2f1f93c5163949681c) by @jeremad ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3222))
- data/gitlab_group_provisioned_users:  [Fix pagination for gitlab_group_provisioned_users data source](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/33766638c5fff8cf0133a266a70744644e1de142) by @kunal261708 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3203))
- resource/gitlab_group_security_policy_attachment:  [Allow security policy attachments when creating group in same apply](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/9339a14485c880945d5a808a3506614547725f69) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3186))
- resource/gitlab_compliance_framework:  [Improve security on compliance framework resource by using Variables for GraphQL](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/0fa13982f8a490760f8381b7cee25bd8c00970d2) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3201))

## 19.2.1 (2026-07-22)

### BUG FIXES (1 change)

- resource/gitlab_branch_protection:  [Fix error due to API-injected defaults for explicitly empty allowed_to_* slices in branch protection (issue #6861)](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/2864247e4135b2e361b22714674d6fcc799339bd) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3193))

## 19.2.0 (2026-07-16)

Note - we've updated the way we generate changelogs slightly in this release in order to make generating them easier for the maintainer group. As a result, new resources and improvements to existing resources
will now both be grouped under "FEATURES" instead of called out in separate categories.

### KNOWN ISSUE (1 issue)

There is a known issue currently with the `gitlab_project_label` and `gitlab_group_label` resources, and their
corresponding `gitlab_project_label` and `gitlab_group_label` data sources. When using provider versions 18.0 -> 19.1
with GitLab 19.2.0, the provider will return an error, or will result in a plan-after-apply due to a bug with the
project/group labels "get single label by ID" API. See https://gitlab.com/gitlab-org/gitlab/-/work_items/606194 for
more details. We have applied a patch to these resources and data sources temporarily to use the List API instead
so that users can continue to use them, but this patch will only be available if you upgrade to the 19.2 version of
the provider.


### FEATURES (9 changes)

- resource/gitlab_group_security_policy_attachment:  [Add timeout block support to group_security_policy_attachment](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/6b93782ee82ad7a57f48076483b4fcbb8e7c0220) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3182))
- resource/gitlab_admin_role, resource/gitlab_member_role:  [Add admin_role resources, allowing the management of custom admin roles](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/a14f83a8108b768054e985719d1d847d352694ae) by @gkepas ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3171))
- resource/gitlab_project_secret_detection_validity_checks:  [Add gitlab_project_secret_detection_validity_checks resource, allowing management of secrets detection checks on Projects](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/7cf8f2073beac1bbc8a23446376cf1aa4dfcc945) by @gkepas ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3168))
- data/gitlab_group, data/gitlab_groups:  [Add 9 missing group attributes](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/c11a1a21172d41edda060fc419ed56cf2a4d257d) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3159))
- resource/gitlab_member_role:  [Add SECURITY_MANAGER to allowedBaseAccessLevels in gitlab_member_role](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/27434fac0a701fa8f4cd7129f81b7e7aea7d0c4d) by @mohamedmongy96 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3155))
- resource/gitlab_project:  [Add issue_branch_template attribute to gitlab_project resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d28624219ecb8a1de4f3f42b46f91ebb7d9b0fc7) by @lu.cesarano ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3150))
- data/gitlab_project_error_tracking_settings, resource/gitlab_project_error_tracking_client_key, resource/gitlab_project_error_tracking_settings:  [Add resources to allow managing the error tracking settings](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/5e2b479b854f3c30461466fd31adb162d42901fe) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3129))
- resource/gitlab_group_access_token, resource/gitlab_group_ldap_link, resource/gitlab_group_membership, resource/gitlab_group_share_group, resource/gitlab_project_access_token, resource/gitlab_project_membership, resource/gitlab_project_share_group:  [Add security manager access level as an allowed access level](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/2f6d5a5bc9a37456389c0dfb2cd99d3a11bd5a94) by @kimsondrup ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3124))
- [Add ability to validate attributes based off offering (CE vs EE)](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/c75cecc7a16248af5fa878d73646ac5e7a661dbe) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3112))

### BUG FIXES (7 changes)

- resource/gitlab_group_membership:  [fix: handle 404 gracefully on gitlab_group_membership delete](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/92fcc5d0af709d7072a85d02a8bea6b060a6561a) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3181))
- resource/gitlab_branch_protection:  [Add harden check post-operation to branch protection](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/08ff3e78334abd8d7d3c186e95957dc660a286ab) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3179))
- resource/gitlab_branch_protection:  [fix: handle 404 gracefully on gitlab_branch_protection delete](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/3546219cff855b03e8302c16095bd3b92b7b1264) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3176))
- resource/gitlab_project_target_branch_rule:  [Guard against errors in branch rule resources](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/bfef46fb23126465da9de6a1e24989d14cf27d49) by @gkepas ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3173))
- resource/gitlab_branch_protection:  [Guard branch_protection with pure access-level entries checks](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/9bfeb8a9cdfb81e89c09480ef9a6a67ac6120f19) by @gkepas ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3166))
- resource/gitlab_project_job_token_scopes:  [Fix self-reference filtering for uppercase project paths in gitlab_project_job_token_scopes](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/b05947d28228c5e9543dc15ef079395df1651d6d) by @catarina_ferreira ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3114))
- data/gitlab_pipeline_schedule, data/gitlab_pipeline_schedules:  [Fix nil pointer issue when pipeline schedule owner is deleted](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/548f603f0688b4e6b5666d63f60d0af0fee4953b) by @Vinay0910 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3075))

## 19.1.0 (2026-06-18)

### FEATURES (6 changes)

- resource/gitlab_application_settings:  [Add secret_push_protection_available in gitlab_application_settings](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/18bd199e97c6f2a2fa7f40a0333ae859606a27c3) by @rizart_d ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3142)) 
- resource/gitlab_saved_reply:  [Add gitlab_user_saved_reply, gitlab_group_saved_reply,...](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/6cc07f6816052cef9569a83de353753cbff4c870) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3116)) 
- resource/gitlab_group_branch_protection:  [Add gitlab_group_branch_protection resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/86d18a42e7f099b6137e1f1e471b24e6cf3291ae) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3085)) 
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects:  [feat: Add ci_display_pipeline_variables parameter to gitlab_project](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/c4f48a86546237ee404c0ca6aa996a2f1986cf39) by @gatlavishweshwarreddy26 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3091)) 
- resource/gitlab_group_hook, resource/gitlab_project_hook:  [Add `url_variables` attribute to project_hook and group_hook to enable masking](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/c1d72914f11c26c5ae5d5501611e0a6bd395d604) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3069)) 
- data/gitlab_group_service_account, data/gitlab_instance_service_account, data/gitlab_project_service_account, resource/gitlab_group_service_account, resource/gitlab_instance_service_account, resource/gitlab_project_service_account:  [Add resource and data for project service account](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/3239dc99b9da757ca145d476cd6ddf0711311198) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3099))

### IMPROVEMENTS (12 changes)

- resource/gitlab_project_integration_jira:  [Add support for Jira Service Accounts in project integration](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/34611c94fb71997dfda9b557dfc1fac6e684451a) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3139)) 
- resource/gitlab_group_service_account:  [Harden name updates in gitlab_group_service_account](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/bde3e196166d555cb230c23848159f16faa034a6) by @skarbek ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3135)) 
- resource/gitlab_group_saml_link:  [Add security_manager access level support to gitlab_group_saml_link resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/56c6f830824d10549c4fac47a4e4a8a83ed80345) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3140)) 
- resource/gitlab_project_hook:  [Add missing events on project/group hooks](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/836b710966b1f96e5cfee47615d69aba8f26b899) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3136)) 
- resource/gitlab_system_hook:  [Implement Update, align hook schemas](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/a8db3a3c48ed9fb9c94cd80058db0545f492b42a) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3125)) 
- resource/gitlab_group_hook:  [Add milestone_events and resource_access_token_events to gitlab_group_hook](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/7e4994416113b04c0e2d2d37ba70a9959f336b40) by @gatlavishweshwarreddy26 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3122)) 
- resource/gitlab_member_role:  [Add several new permissions to gitlab_member_role resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/9af40972a751c61841dba6a3afc2ee45c74d9169) by @gatlavishweshwarreddy26 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3121)) 
- data/gitlab_project:  [Add `active` to data projects and marked_for_deletion to data project](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/8d0daeb9d4ce61653ccbc386c38d21438db49150) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3101)) 
- data/gitlab_group_hook, data/gitlab_group_hooks, data/gitlab_project_hook, data/gitlab_project_hooks, data/gitlab_system_hook, data/gitlab_system_hooks, resource/gitlab_group_hook, resource/gitlab_project_hook, resource/gitlab_system_hook:  [Add signing keys to project/group/system](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/b10557dd4295ecf6ae2a2f2f5b32f5cecd7cad2e) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3093))
- data/gitlab_project, data/gitlab_projects, resource/gitlab_project:  [Align gitlab_project and gitlab_projects data source models](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/b3196fa0c4354bfbfb4fe31deaf582a07867f962) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3108))
- data/gitlab_group, data/gitlab_groups:  [Align gitlab_group and gitlab_groups data source models](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/38b7d27bfc0bee066ca2e2d1dfa0b8dc014e11d6) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3111))
- data/gitlab_group_label, data/gitlab_group_labels, data/gitlab_project_label, data/gitlab_project_labels, resource/gitlab_project_label:  [Add priority to project label](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/c2cdf4db4cc60b8001af715f31fa5e18cc2178d0) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3130))

### BUG FIXES (7 changes)

- datasource/gitlab_group_subgroups:  [Fix non-functional attributes in datasource gitlab_group_subgroups](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/5a74d7881e9635a8c00e17d116e847815bccf2dc) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3131)) 
- resource/gitlab_group_service_account:  [fix: allow in-place update of skip_wait_for_deletion on group service account](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/876e5f293676e8f53ccda43b3f1763e958eced3c) by @patrickrice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3128)) 
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects:  [Fix project pipeline cancellation value](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/f1a8452b27b584aa7e655b0f3382b4d5f8807787) by @lzoz ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3068)) 
- resource/gitlab_project_job_token_scopes:  [Fix project job token scopes migration from 18.X -> 19.0+ releases](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/0aaea197443c44a0eaa20eeb2f8fb9f4764e84a0) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3100)) 
- resource/gitlab_system_hook:  [fix: prevent nil pointer panic in gitlab_system_hook Create when token is not set](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/faa4851ec38d5a0570ad189603c9f5b2ee60b6c1) by @gatlavishweshwarreddy26 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3120))
- resource/gitlab_project_job_token_scopes:  [Avoid 400 when importing gitlab_project_job_token_scopes with enabled not set](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d8293bb9af3a4c66ea3d2b66d794f384e9f8061f) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3107))
- resource/gitlab_group_deploy_token:  [Add state mover for gitlab_group_deploy_token](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/8947220481bfcc16b21e7106bd38c738c127da36) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3126))

## 19.0.0 (2026-05-21)

### BREAKING CHANGES (11 changes)

See the 19.0 upgrade guide for more information.

- datasource/gitlab_group_hook, datasource/gitlab_group_hooks, datasource/gitlab_project_hook, datasource/gitlab_project_hooks: [Remove always blank token attributes from data sources](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/1ba510ded205078d2b7de65b7e15dfd01e3dd56b) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3052))
- datasource/gitlab_project_protected_branch, datasource/gitlab_project_protected_branches, resource/gitlab_branch_protection: [Add access_level attribute to allowed_to_* properties](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/a4f31bf1fafd93d99641dab73e3fceb7b3e75cb1) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2920))
- resource/gitlab_deploy_token, resource/gitlab_project_mirror, resource/gitlab_runner, resource/gitlab_label: [Remove deprecated resources](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/cee7ae5c0fc9f9eafeea0c8e460fdf2f529ff7e3) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3051))
- resource/gitlab_integration_github, resource/gitlab_integration_microsoft_teams, resource/gitlab_integration_pipelines_email: [Remove old integration resources 4](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/52922ea90db2a72c4385206714860272aca84e4f) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3050))
- resource/gitlab_integration_emails_on_push, resource/gitlab_integration_redmine, resource/gitlab_integration_telegram: [Remove old integration resources 2](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/375100dde125dce5c382c506c0497731bc3f797f) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3048))
- resource/gitlab_integration_external_wiki, resource/gitlab_integration_jira, resource/gitlab_integration_mattermost: [Remove old integration resources 3](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/c64a581767e8f6d17b4f9c79ee43ff1624810ff0) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3049))
- resource/gitlab_integration_custom_issue_tracker, resource/gitlab_integration_harbor, resource/gitlab_integration_jenkins: [Remove old integration resources](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/c7437503e4516f18821642b4e34176737bd92b9c) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3047))
- resource/gitlab_project_job_token_scopes: [Remove gitlab_project_job_token_scopes.project_id](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/ba37dc5e6231397e2e3d8a11599a7518d68ac6b8) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3053))
- datasource/gitlab_projects:  [Migrate projects datasource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/6cc63151741755bb878868db817affefca7ea6d3) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3073))
- datasource/gitlab_project, datasource/gitlab_project_membership, datasource/gitlab_repository_tree, resource/gitlab_project_protected_environment: [Remove deprecated attributes 2](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/57ab08651771895eef3fdbed4b7a54719fe05332) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3057))
- resource/gitlab_integration_slack, resource/gitlab_project, resource/gitlab_project_share_group, resource/gitlab_application_settings: [Remove deprecated attributes from various resources](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/523c6490833ab4ad6e8d8756e193bc278eb3d713) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3055))

### FEATURES (11 changes)

- resource/gitlab_project:  [Add support for `archive_on_destroy`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/a1e38640f7ac8bfd6ad9d21f60a7ae4f52fb9524) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3083))
- resource/gitlab_group_saml_link:  [add Support `minimal` access levels for `gitlab_group_saml_link`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/79a4b10f5cb248bf8d9d869557efae8ebe5c53b6) by @ash-abdellatif ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3087))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects:  [Add package_registry_access_level to gitlab_project resource and datasources](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/4e2fe508b6f2262f2210714aca5b6175aed1019a) by @aishahsofea ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3074))
- resource/gitlab_group_service_account:  [Add skip_wait_for_deletion attribute to gitlab_group_service_account](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/915da218638ffd01fcf7732119ca92b660bb77f7) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3079))
- resource/gitlab_group_integration_harbor:  [feat: Add gitlab_group_integration_harbor resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/9317e046e5ee2f0850aa0d9ef6c414a8ac2f1cac) by @HamzaHassanain ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2881))
- resource/gitlab_project_integration_datadog:  [Implement project Datadog integration](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/76059aa7c99a3d8cb31175023c2e54d2edbd6c5e) by @aishahsofea ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3036))
- resource/gitlab_application_settings: [Add session_expire_from_init on gitlab_application_settings](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/495422b00a5e3f57cb825d0810f9d938073e7164) by @ric.gato ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3039))
- resource/gitlab_application_settings: [Add pages_unique_domain_default_enabled to gitlab_application_settings](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/6bdb5e19a5b561f2ad0609ad13177e5e02863269) by @aishahsofea ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3072))
- resource/gitlab_project_push_mirror: [Add host_keys for push_mirror.](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/835b0105bac4eb5c5fd38f12fd6f71e388177c61) by @jspagnola ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3023))
- resource/gitlab_project_integration_google_chat: [Add gitlab_project_integration_google_chat resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/53de71a791353259df636064818a2fd37f37b577) by @mohamedmongy96 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2945))
- resource/gitlab_application_settings: [Support disable_password_authentication_for_users_with_sso_identities](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/e560576ea8b10729a4f2ca4d6ae342edac914007) by @loelu ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3082))

### IMPROVEMENTS (1 changes)

- [Fix typos in documentation](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/ca39e4579427dc787068f2a4ce6dd5989bf852bd) by @hhubert14 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3066))

### BUG FIXES (5 changes)

- data/gitlab_projects:  [Fix defaults in datasource gitlab_projects](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/dbcdb526ec6cb665295d5e5e04da7a30b99da7c7) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3095))
- resource/gitlab_application_settings: [Fix bug where ci_job_live_trace_enabled setting has no effect](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/6c4198414eb467ddac7d217690f9b4371098f304) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3056))
- resource/gitlab_user_runner: [Amend gitlab_user_runner to save first group_id in API response](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/21f0ae4a544bb99737d92bdcfa882ee35b2cfd44) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3028))
- resource/gitlab_project_level_mr_approvals: [Project MR Approvals, deprecate require_password_to_approve, add replacement](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/593d3e9d699cb01a10d75aed87b31cf2faca68b3) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3042))
- resource/gitlab_project_hook: [Fix: `gitlab_project_hook` update fails when computed identity attributes are unknown in plan](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/890fd66298f1ef080a80b2ed407136b7e807853c) by @fatmcgav ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3067))

## 18.11.0 (2026-04-16)

### FEATURES (4 changes)

- resource/gitlab_group_hook:  [Add project_events attribute to gitlab_group_hook resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/103e03288e41e99baa79b6716d6e530891ba0535) by @hhubert14 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3022)) 
- resource/gitlab_application_settings:  [Kroki application settings](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/75a0c99da25e0c55bdeee32e015ef446bdd05515) by @dobybaxter127 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3012)) 
- resource/gitlab_project_container_tag_protection:  [add container tag protection resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/fae588caaaf487421eb882c80fbc954bad40bf4a) by @koken.sha ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2958)) 
- resource/gitlab_application_settings:  [Add GitLab throttle authenticated lfs Application Settings](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/4d99aecf0e78804e63e7b723fee20a878cd730bf) by @12bodickyn ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2968)) 

### IMPROVEMENTS (1 change)

- resource/gitlab_project_pipeline_trigger:  [refactor: migrate pipeline_trigger to Framework](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/72ee527c824f4dab8c117202d256fb7231634e8d) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3011)) 

### BUG FIXES (3 changes)

- resource/gitlab_pipeline_schedule:  [Update pipeline schedule implementation to be type sensitive](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/5682325658850769bbab4b6e2d4ab9a7671e5ac2) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3018)) 
- resource/gitlab_project_security_policy_attachment:  [Unable to attach policy to project in same apply that creates project](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/1cef08c61715d1b161191649892fa7e468c9c30d) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3009)) 
- resource/gitlab_personal_access_token (multiple):  [Fix parse error when expiresAt is null for access tokens](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/fec7de2c324380bd456241ba0ec8eef41f3ba056) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/3000))

## 18.10.0 (2026-03-19)

### FEATURES (9 changes)

- resource/gitlab_project_integration_matrix:  [Add new resource for managing Matrix integrations](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/9f5d976db546ae302f7c85941a37986b0c6ab164) by @aishahsofea ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2860)) 
- resource/gitlab_runner_controller:  [Implement resources and data sources for runner controllers](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/5ef30e0d86e5a3242aaf0b92bb33b06573550530) by @timofurrer ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2969)) 
- resource/gitlab_runner_controller_instance_scope:  [Implement resources and data sources for runner controllers](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/5ef30e0d86e5a3242aaf0b92bb33b06573550530) by @timofurrer ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2969)) 
- resource/gitlab_runner_controller_runner_scope:  [Implement resources and data sources for runner controllers](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/5ef30e0d86e5a3242aaf0b92bb33b06573550530) by @timofurrer ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2969)) 
- resource/gitlab_runner_controller_token:  [Implement resources and data sources for runner controllers](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/5ef30e0d86e5a3242aaf0b92bb33b06573550530) by @timofurrer ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2969)) 
- resource/gitlab_group_integration_microsoft_teams:  [feat: Implement `resource_gitlab_group_integration_microsoft_teams`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/867c58735869d9c5ba7dd568522e79468dbff955) by @aishahsofea ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2851)) 
- datasource/gitlab_runner_controller:  [Implement resources and data sources for runner controllers](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/5ef30e0d86e5a3242aaf0b92bb33b06573550530) by @timofurrer ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2969)) 
- datasource/gitlab_runner_controller_scopes:  [Implement resources and data sources for runner controllers](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/5ef30e0d86e5a3242aaf0b92bb33b06573550530) by @timofurrer ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2969)) 
- datasource/gitlab_runner_controllers:  [Implement resources and data sources for runner controllers](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/5ef30e0d86e5a3242aaf0b92bb33b06573550530) by @timofurrer ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2969)) 

### IMPROVEMENTS (14 changes)

- resource/gitlab_application_settings:  [feat: Add ci_job_live_trace_enabled to Application Settings](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/e3ea5f2d7effd48bc321c0226ab9be0ffc4f18a1) by @gnall_bah ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2952)) 
- resource/gitlab_application_settings:  [Add support for "Inactive project and group access token retention period" setting](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/15a7555ebe419b9b16c20047bd8ed93348c50147) by @preethiatchudan ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2987)) 
- resource/gitlab_application_settings:  [Add lock_memberships_to_saml to application settings](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/23d0f8dd896df79563db9020f3652982752bb0db) by @mohamedmongy96 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2964)) 
- resource/gitlab_application_settings:  [Add mergerequest approval settings](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/ced79d510aa40f845786779fdec7399423d795a6) by @preethiatchudan ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2976)) 
- resource/gitlab_application_settings:  [Add code_owner_approval_required to gitlab_group and gitlab_application_settings resources](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/0dab010ce0789aa93bf3a9c02a021cd04f6b1f53) by @adi_bhutani ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2956)) 
- resource/gitlab_group:  [Add code_owner_approval_required to gitlab_group and gitlab_application_settings resources](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/0dab010ce0789aa93bf3a9c02a021cd04f6b1f53) by @adi_bhutani ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2956)) 
- resource/gitlab_project_share_group:  [Add expires_at attribute to gitlab_project_share_group resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/77f7371f6a5eff98c1b337e9d8e7d545af2b61cc) by @wscix ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2855)) 
- resource/gitlab_pipeline_schedule:  [Add support for pipeline schedules inputs](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d233ea11072ace2752f4cc9236ffb9498caa274a) by @n.h.long.9697 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2926)) 
- resource/gitlab_project_integration_jenkins:  [Allow migration using the `moved` block between from gitlab_integration_jenkins to this resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d01d978c30e2534ba98c8d230980b149ac24d687) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2933)) 
- resource/gitlab_group_hooks:  [Add support for `member_events`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/94b82c490f29f0272607e7698ab78279bde1ed44) by @mohamedmongy96 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2944)) 
- resource/gitlab_project_integration_telegram:  [Allow migration using the `moved` block between from gitlab_integration_telegram to this resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/e07931316e39d30bab2600a6b5cd98785318bc7d) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2935)) 
- resource/gitlab_project_integration_harbor:  [Allow migration using the `moved` block between from gitlab_integration_harbor to this resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/17d1a14c677657b013e0fc7af5f0446f53f28b64) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2932)) 
- resource/gitlab_user:  [Add the ability to configure the `delete` timeout for `gitlab_user`. The default timeout for deleting `gitlab_user` has been increased from 10m -> 45m to account for destroying users in resource constrained GitLab instances](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/610eaebb57fc4ee16f3aaa19660ddfb180050c61) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2963)) 
- datasource/gitlab_user:  [Add public_email attribute for gitlab_user data source](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/472c2fab552aa1d2e08fb85f88483b7e8ed60323) by @mohamed.othman27 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2942)) 

### BUG FIXES (8 changes)

- resource/gitlab_tag_protection:  [Remove `created_before_destroy` recommendation in the documentation](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d6440c34f3dac6e5a9493d0da379a1fa85d7aed4) by @qerub ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2998)) 
- resource/gitlab_project_protected_environment:  [Fix a provider error when group_inheritance_type=0](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/50be6196f1435fce6dcbc19cedf3845d16409ed5) by @mbyrne1 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2929)) 
- resource/gitlab_group_protected_environment:  [Fix a provider error when group_inheritance_type=0](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/50be6196f1435fce6dcbc19cedf3845d16409ed5) by @mbyrne1 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2929)) 
- resource/gitlab_release:  [Have consistent date format for project releases](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/31208cab4730be5b90dcdb6b73923210a722391c) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2948)) 
- resource/gitlab_value_stream_analytics:  [Fix value stream resource to allow creation at same time as group/project](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/913d30506385c057b4a7bddeb8584891d3e34de8) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2955)) 
- resource/gitlab_group_security_policy_attachment:  [Handle out-of-band deletion of policy attachment](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/7e0ca334b811278830862f43f50a16427e6d21e5) by @mohamed.othman27 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2943)) 
- resource/gitlab_project_push_mirror: :  [Detect credential changes properly in project mirror URL](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d601f8b3969fc57ce03539f268f35b8b3892e535) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2863))
- resource/gitlab_push_mirror:  [Detect credential changes properly in project mirror URL](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d601f8b3969fc57ce03539f268f35b8b3892e535) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2863))

## 18.9.0 (2026-02-19)

### FEATURES (5 changes)

- datasource/gitlab_project_label, datasource/gitlab_project_labels:  [Gitlab project label/labels datasource implementation](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/73c1b8219f2dc96fd0d368b1bde6b7c77dc503eb) by @bastian82 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2890))
- resource/gitlab_application_settings:  [Add notify_on_unknown_sign_in in Application Settings](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/15675826d1aa5589e9ace5972314da36bc5abcdd) by @12bodickyn ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2928))
- resource/gitlab_group_integration_mattermost:  [Add gitlab_group_integration_mattermost resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/85e2c3a5377657536ac35ce10791d4c237fb58d7) by @HamzaHassanain ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2909))
- resource/gitlab_project_hook, datasource/gitlab_project_hook, datasource/gitlab_project_hooks:  [Add emoji_events support to gitlab_project_hook resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/8568dbd04e316fb1cc10fd1bd1baa7d01b002c3a) by @yugannkt ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2902))
- resource/gitlab_project, resource/gitlab_group:  [Add max_artifacts_size attribute to group and project resources](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/fb8b39f98e8f8049d09d2466fc849a3de36cb98c) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2883))

### IMPROVEMENTS (10 changes)

- resource/gitlab_project_integration_github:  [refactor: migrate github integration to framework](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/e2897f502ea89dffcd678a4e7d612e8512dbd4f1) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2936))
- [Fix `make testacc-up`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/4df1a31f55d73b9682d3f47fd13702903d60c2db) by @SinaMoghaddas ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2911))
- resource/gitlab_group_ldap_link:  [Improve error message when gitlab_group_ldap_link.id is invalid](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/054a186ca3ec4232667bb1439de5d6d92016db9f) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2914))
- data/gitlab_project_branches:  [Add regex/search filters](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/fa0ae4f3ff3ac6e07975c1584da5d933d8e00e41) by @SinaMoghaddas ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2780))
- resource/gitlab_project:  [Deprecate old `gitlab_project` mirror fields](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/6c9e08e7c9577e52bcd56b3bc49113a224fa4089) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2906))
- [Fix grammar in resource descriptions](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/5231d8844491d7325679cc786dcf35847946380b) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2905))
- resource/gitlab_tag_protection:  [Add deploy_key_id support to gitlab_tag_protection resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/ef81cd2f5141162463c0f0be23cff9a0d069d1b6) by @yugannkt ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2900))
- resource/gitlab_project_milestone:  [refactor: migrate gitlab_project_milestone to Framework](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/10ee006128a0f3ed5c3bbc9d2bd3c72c427d0f4c) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2880))
- [Update 19.0 Migration guide for state move info](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/ffdf35843d7b7d2da18e974d0730699fe3fdb147) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2893))
- resource/gitlab_project_integration_external_wiki:  [refactor: migrate external_wiki to framework](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/b9eb1d2889fcbd8cc11ca24c8c2ff452eaee455d) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2878))

### BUG FIXES (2 changes)

- resource/gitlab_deploy_token, resource/gitlab_project_deploy_token:  [Add support to `gitlab_project_deploy_token` for cross-resource state move actions](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/67c654503eeb2351ddc00a4e61db01fe1b8d3a21) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2892))
- resource/gitlab_project_deploy_token:  [Gracefully delete project deploy token if project was moved](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/e55ac48b440ba283dbffbe4ce642eaf5a1463447) by @timofurrer ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2885))
- resource/gitlab_release:  [Fix ability to create releases with milestones](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/5695232cc088f706d75200953df769e21be094fa) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2939))

## 18.8.2 (2026-01-20)

### BUG FIXES (1 change)

- resource/gitlab_project:  [Fix a bug that causes perpetual planned changes when using `gitlab_project_pull_mirror` with `gitlab_project`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/ef8a8f3541518cfc92580e3cc69aa7274774f0f0) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2882))

## 18.8.1 (2026-01-18)

### IMPROVEMENTS (2 change)

- resource/gitlab_project_hook:  [Support vulnerability events in gitlab project hooks](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/edb664b932f0cd4d54e0e7503be8081864274e7d) by @nopejs ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2875))
- resource/gitlab_group_hook:  [Support vulnerability events in gitlab group hooks](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/edb664b932f0cd4d54e0e7503be8081864274e7d) by @nopejs ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2875))

### BUG FIXES (2 change)

- resource/gitlab_group_service_account_access_token:  [Fix a bug where service accounts with more than 20 access tokens could show a replace operation when one was not needed](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/0ecf2f4f0216e4f2b5e837bb197d7305f3e2f2fc) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2872))
- resource/gitlab_group_service_account_access_token:  [Fix a bug where group full namespace values caused errors when used with `group` instead of the ID](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/0ecf2f4f0216e4f2b5e837bb197d7305f3e2f2fc) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2872))

## 18.8.0 (2026-01-15)

### FEATURES (5 changes)

- resource/gitlab_secure_file:  [Add new resource for managing secure files on a project](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/12f6ebd1caf472d41868a5ee4766a18484390d54) by @jack1902 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2767))
- resource/gitlab_project_issue_link:  [Add new resource for managing project issue links](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/c8b967125c02ec4ecaf18838df69c28e87ff93fe) by @aishahsofea ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2840))
- resource/gitlab_project_package_dependency_proxy:  [Add new resource for managing package dependency proxy settings for a project](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/18be21512a78d3a6dfbb08d50ef5f7aff714abe3) by @vijeta004 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2802))
- resource/gitlab_project_cicd_catalog:  [Add new resource for registering a project in the CI/CD catalog](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/bf0fcfa20c00ceba641dcc12029054c0385db338) by @n.h.long.9697 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2816))
- resource/gitlab_project_pull_mirror:  [Add new resource for managing pull mirror configurations](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/156aea857ab9d896fc8b0b56902f80ecfc9ceac0) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2790))

### IMPROVEMENTS (4 changes)

- resource/gitlab_group:  [Add allow merge missing options to group resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/7fdfaafa40c820507d0c38f5226350064b72d435) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2862))
- resource/gitlab_group_share_group:  [Don't fetch projects when reading group shares to increase performance in...](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/90b8bebe9f430135db36b62ad8ca0d64f4325485) by @mdroessler ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2819))
- resource/gitlab_project_tag:  [refactor: migrate gitlab_project_tag to Framework](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/349c4613ff4d87005a0ae78886f1d9267e1b1d7d) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2846))
- data/gitlab_group_membership:  [Add support for `group_saml_identity`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/2b56ed9e3bc5c4e5cb42b6bbc58953237a5d6346) by @hamzahassanain067 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2852))

### BUG FIXES (4 changes)

- resource/gitlab_project_variable && resource/gitlab_group_variable:  [Fix `hidden` causing project_variable and group_variable to force replacement when not configured](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/b626c5dbeff491a7f7f2230b4ae6ffed749f5341) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2838))
- resource/gitlab_project_access_token, resource/gitlab_personal_access_token, resource/gitlab_group_service_account_access_token, resource/gitlab_group_access_token:  [fix: inconsistent result on token rotation](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/468c9d219b55e876e12c1b10178c59c2a28eb2a5) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2841))
- resource/gitlab_group:  [Switch gitlab_group.ip_restriction_ranges to set to prevent endless diff](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/af42fe4fcc519d74e7b8e2e497c80f08d9433990) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2832))
- resource/gitlab_group_service_account_access_token:  [fix: user dedicated API to handle Group service account tokens](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/9253647dccf20d0379dbf21867838eaeb85d315f) by @jeremy.tellaa ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2793))

## 18.7.0 (2025-12-18)

### FEATURES (5 changes)

- resource/gitlab_user_avatar:  [Add a new resource for managing avatars on project, group, and service account users](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/0fa637212011a84affdebc670635ed1640611ad1) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2766))
- data/gitlab_security_policy_document:  [Add a datasource to generate policy file YAML using native HCL](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/b6c56dce8045af6c78fe4558040a0591a45d0eac) by @ccorona2 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2811))
- data/gitlab_group_service_account_access_tokens:  [Add new data source for reading group service account access token metadata](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/6236eaa47aef6f0ca58456e15a610ab4b53562e0) by @vijeta004 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2805))
- data/gitlab_secure_file:  [Add new data source for reading secure files](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d39194ac07762e2b7492286ffcd68a174d1445f5) by @jack1902 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2803))
- data/gitlab_project_issue_label_events:  [Add new data source for users to retrieve label events for an issue](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/ec7fd6b906f3cc4cc640b8d36e1ac0d397ca0b40) by @chanmickyyun ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2783))

### IMPROVEMENTS (3 changes)

- resource/gitlab_group:  [Validate group name and stub at plan-time instead of apply-time](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/36ed196dad2392fecd542ad7f1a259aea519f65a) by @SinaMoghaddas ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2778))
- data/gitlab_project:  [Add support for merge_trains_skip_train_allowed](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/928e2780e204b108c011558bf675a0af1a5a9efa) ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2817))
- resource/gitlab_member_role:  [Add missing permissions](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/8244cac7a52536514cafe06c0c9e63ce684f009b) by @u.kilianpaquier ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2785))

### BUG FIXES (3 changes)

- resource/gitlab_branch:  [Fixed an issue where updating branch name caused "Invalid resource ID format"](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/2912a2cd29f43e0e1a88fa5b8bcc2b6b6e7a3eee) ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2825))
- resource/gitlab_group_service_account:  [Fixed an issue where read error caused service accounts to be flagged as deleted](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/1ca9337d420ac99baefeb45a4697ea1949636912) ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2814))
- docs:  [Fixed broken or redirected documentation links](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/1c80354fa10ea590036ee44b0d55ef49098fff47) ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2827))

## 18.6.1 (2025-11-21)

### BUG FIXES (1 change)

- docs: [Clear old version of GitHub docs before copying new version in](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/c483add6ead058010c38d832d52039ca20f1da8f) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2786))

## 18.6.0 (2025-11-20)

### FEATURES (2 changes)

- datasource/gitlab_artifact_file:  [Add gitlab_artifact_file data source](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/daa9e77111ff0704f0866ad7bda017fb1326eead) by @vijeta004 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2721))
- datasource/gitlab_member_role:  [Add new datasource for retrieving member role](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/9ecffc646679b557418d61703e604b5975bcf26b) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2709))

### IMPROVEMENTS (3 changes)

- resource/gitlab_project_protected_environment:  [chore: improved the docs gitlab-project-protected-environment docs](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/512468d86eac2f95aa231ec5222072345b231481) by @bas.bremer ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2762))
- resource/gitlab_deploy_key_enable:  [Migrate gitlab_deploy_key_enable from SDK to framework plugin](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/2b1425916bb5b18717dbe544a1a3e089097eb8f0) ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2757))
- datasource/gitlab_project_protected_branch:  [Harden the protected branch test](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/9f2e1729bc0f952d40055b3b25e5abf428b1ea9f) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2754))

### BUGS (3 changes)

- resource/gitlab_group:  [Update logging statement when retrieving push rules to be DEBUG instead of ERROR to prevent confusion](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/fdcf38d1f8326cc450875d69c5d90adf63ec5d96) by @qerub ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2781))
- resource/gitlab_group_access_token, resource/gitlab_group_service_account_token, resource/gitlab_personal_access_token, resource/gitlab_project_access_token, resource/gitlab_user_impersonation_token, resource/gitlab_project_membership [Fix an issue where nil `expiry_date` could cause a problem when refreshing tokens](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/384118d321de48389d960e662da0381655398170) by @vijeta004 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2722))
- resource/gitlab_project_access_token, resource/gitlab_group_access_token, resource/gitlab_personal_access_token, resource/gitlab_group_service_account_access_token:  [fix(tokens): Update Access Token Validation Logic to only update token when expiry_date changes](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/a22cb35a10b793cfaaae8a97eb6f2652dc865cf2) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2759))

## 18.5.0 (2025-10-14)

### FEATURES (2 changes)

- datasource/gitlab_project_approval_rules:  [Add New Data Source for GitLab Project Approval Rules](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/93fe466255fcbf41bc19e1faf708bb9f3e704df6) by @markwork ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2624))
- resource/gitlab_group_service_account:  [Add support for custom timeouts to `gitlab_group_service_account`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/1e57cac88865beed668edfefb8293a79d4d77036) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2689))

### IMPROVEMENTS (2 changes)

- datasource/gitlab_projects:  [Deprecate datasource gitlab_projects._links](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/55e58137) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2744))
- resource/gitlab_project:  [Add project resource group default process mode](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/ed55f6f4974dc5ef1f68f6f341ed77eb690b0269) by @n.h.long.9697 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2692))

### DOCUMENTATION (2 changes)

- [Add missing deprecation notices to some resources and datasources](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/2cd6b09d) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2745))
- [Ensure deprecation notices properly display in the docs](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/6c7f8b79) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2743))

### BUG FIXES (3 changes)

- resource/gitlab_application_settings:  [Fix mapping package_metadata_purl_types in update](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/b57143a3) by @elC0mpa ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2729))
- resource/gitlab_project_membership:  [`expires_at` now validates that the date is not in the past, which previously caused an API error](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/311bc16f3aee383284025ce7ffdb9a01fa30ec5b) by @elC0mpa ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2712))
- resource/gitlab_project_membership,resource/gitlab_group_membership:  [`member_role_id` will now be removed if not specified in the config, allowing users to revert to base roles](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/b503771e5f56d03645ffab646ea7e72ef3911a8a) by @elC0mpa ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2713))

## 18.4.1 (2025-09-23)

### IMPROVEMENTS (1 change)

- Bumped GitLab client-go dependency to v0.148.0 to improve default retry policy ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2677))

## 18.4.0 (2025-09-18)

### FEATURES (2 changes)

- resource/gitlab_group_level_mr_approvals:  [Add group level merge request approvals resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/4b8e3977ea9caaef1346ffc63f2a2da2bffadd49) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2588))
- resource/gitlab_project_external_status_check:  [Add new resource for project external status checks](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/72fd42ed6093b3a87d1ed22d3d30d34f2194ef43) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2633))

### IMPROVEMENTS (1 change)

- resource/gitlab_project_hook:  [Update docs to indicate which version of GitLab is required to use custom headers](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d61ae3b605a28b3535f2d28527e79941b62500e9) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2663))

### BUG FIXES (2 changes)

- resource/gitlab_group_service_account:  [Wait for group service account users to be deleted during destroy](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/5bccb8f83e4e2994af9e19812428c756ca577da8) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2649))
- resource/gitlab_group_share_group: [Add feature flag information for using custom roles](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/70e1ed298d0f28430bb3d9138f2d49282fcd9b9e) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2667))

## 18.3.0 (2025-08-22)

### FEATURES (3 changes)

- [Add new `gitlab_group_deploy_token` and `gitlab_project_deploy_token` resources. The existing generic `gitlab_deploy_token` resource has now been deprecated.](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/888655dc0fe8b5a2733efbf06465164055afbe1c) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2604))
- [Add new `gitlab_group_saml_links` datasource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/e17475001ccb12a5bb0588411e74092f7c2f006f) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2584))
- [Support client-go config file for provider authentication. See more information here: https://gitlab.com/gitlab-org/api/client-go#use-the-config-package-experimental](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/95a83237e7b2a1cb34149591d61a742f1d8ef179) by @timofurrer ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2592))

### IMPROVEMENTS (6 changes)

- resource/gitlab_project_level_notifications:  [Update to handle unknown value validation](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/1bbebb2c0fd8f09f555a88d968c621fed6d662c9) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2600))
- resource/gitlab_group:  [Add support for `administrator` to `project_creation_level`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/2813a1a504a3f7bae3cced0cdedf1016f87ee291) by @aldo.salas1 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2601))
- resource/gitlab_group_security_policy_attachments: [This resource now checks permissions prior to adding the policy, and fails with a informative error if permissions are missing](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/ce294bfe8a1d1980aeb1179c0b908e2bffc4a75e) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2593))
- resource/gitlab_project_security_policy_attachments: [This resource now checks permissions prior to adding the policy, and fails with a informative error if permissions are missing](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/ce294bfe8a1d1980aeb1179c0b908e2bffc4a75e) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2593))
- resource/gitlab_deploy_token: [Add support for previously missing scope options](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/888655dc0fe8b5a2733efbf06465164055afbe1c) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2604))
- resource/gitlab_instance_service_account: [Allow instance service accounts to be created without username and/or name](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/642a9beb08e1248867ac3e0098aa765f65119bdb) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2585))

### BUG FIXES (6 changes)

- resource/gitlab_global_level_notifications:  [Update to handle unknown value validation](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d36f740539b2a54490a50cf3bd1a03cab7981cad) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2595))
- resource/gitlab_project_level_notifications:  [Update to handle unknown value validation](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/1bbebb2c0fd8f09f555a88d968c621fed6d662c9) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2600))
- resource/gitlab_project_protected_environment:  [Fix error in protected environment using unknown deploy attributes](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/ec63e4f688c9cf5a9d1bd6e7ac2999440580dcf1) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2594))
- resource/gitlab_project_integration_github: [Fix a provider panic that occurs when importing a non-existent integration](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/068405a8b0762ca680bed8943d32763bdafe19dc) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2599))
- resource/gitlab_group_dependency_proxy: [Fixed a bug where importing using an `import` block caused an immediate replace](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/7be6298efafe222e23523554bd660f3a5a43d37a) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2607))
- resource/gitlab_group: [Fixed an issue with `permanently_remove_on_delete` that occurred when deleting groups on GitLab versions later than 18.0](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/1a09f11f064069a9e19d26bdf592c5ea608af5b7) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2598))

## 18.2.0 (2025-07-17)

### FEATURES (2 changes)

- datasource/gitlab_project_access_tokens:  [Allows retrieving project access tokens](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/cb2c4c67125ed482d3ef5fda10dadb3d8827a913) by @ruben.aleman ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2575))
- resource/gitlab_project_container_registry_protection:  [Allows managing container registry protections for a project](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/f5c576a7074339a4f507cde8e1d06173059c1112) by @hristiyan.ivanov ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2481))

### IMPROVEMENTS (5 changes)

- resource/gitlab_project:  [Added support for `ci_push_repository_for_job_token_allowed`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/ff388fbb53cce1bf4fc117cab0847fa8badc5c73) by @danilobuerger ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2582))
- resource/gitlab_group_hook:  [Add `emoji_events` support](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/14668982ad0ef42998ed991dc6a6eebf5f58b9de) by @lllkq546449541 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2401))
- resource/gitlab_project_protected_environment:  [Create new `deploy_access_levels_attribute` using an object list instead of nested blocks to enable easier operations with other resources. The existing `deploy_access_levels` is deprecated and will be removed in 19.0.](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/dc0a666da4563169f3022713c1c7e5cdce86c89f) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2472))
- resource/gitlab_group_service_account:  [Allow using custom emails with group service accounts](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d7ded4f95405819a64ba23095e1cfb97e08182d9) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2566))
- resource/gitlab_branch_protection:  [Add `admin` push access level support](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/17d5d6e00e6608b423d57fb1436d86a67ad4fdae) by @netflash ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2558))

### BUG FIXES (2 change)

- resource/gitlab_project_label:  [Fixed a bug that caused a plan operation when a named color was used instead of a hex](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/1a3936f31ef889f3dfc373388ba785240708a748) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2571))
- access token resources:  [Fixed a bug where using an `unknown` value for `scopes` caused an error](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/5b626dc61ac5f7c60509d109f49d4146ad4b4aa4) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2556))

## 18.1.1 (2025-06-20)

### BUG FIXES (1 change)

- resource/gitlab_group_service_account_access_token:  [Fix a bug when using `scopes` with an `unknown` set, resulting in an error message about the provider](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/63e1ef06ab1b63225e0f7ce29c1f2d7f6a2312f7) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2550))

## 18.1.0 (2025-06-19)

### FEATURES (3 changes)

- resource/gitlab_project_merge_request_note:  [New resource allows creating merge request notes](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/1c3b35d3ef30fcea99ba0dc5f633894d33b28961) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2539))
- resource/gitlab_application_appearance:  [New resource allows managing instance-wide application appearance](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/88f6ba10824d98f58db31e5cec6739386fc93f5f) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2516))
- datasource/gitlab_project_merge_requests:  [New datasource allows listing project merge requests](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/58123d3ac1a98145423402cd524cc4cd57556708) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2538))

### IMPROVEMENTS (15 changes)

- resource/gitlab_project:  [Add support for `ci_forward_deployment_rollback_allowed`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/363351360a6f17002e6007d3c8386f6963415177) by @paroose ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2543))
- resource/gitlab_project:  [Add support for `auto_duo_code_review_enabled`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d3ebf4e83271807f8fb96711fc6afd3f043aafa5) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2502))
- resource/gitlab_project:  [Add `branches` option to project resource when forking](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/7ca8035425e2759a24629bee4d2db2b2a6084781) by @Taucher2003 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2476))
- resource/gitlab_group_saml_link:  [Update group access level list for SAML group links to include `planner`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/ab659199f95e86b9a9337f929bc03d56173c62da) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2521))
- resource/gitlab_deploy_key:  [Add support for `expires_at`, allowing expiring project deploy keys](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/2e6418b512340496f7ece5f00b8ccd0769b01a3c) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2517))
- resource/gitlab_project_integration_mattermost:  [Rename mattermost integration resource to clarify that it's project-level. The old resource name is now deprecated.](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/4b10b9d78a3c2fe7f69d037d13e8b42a8c0d28a8) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2507))
- resource/gitlab_project_integration_emails_on_push:  [Rename emails on push integration resource to clarify that it's project-level. The old resource name is now deprecated.](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/0564cf0ae5ed6675cb3052c24fd7127fb565d167) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2503))
- resource/gitlab_project_integration_external_wiki:  [Rename external wiki integration resource to clarify that it's project-level. The old resource name is now deprecated.](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/cab85683d865e4f3ca58db9f7016ac66680e2460) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2504))
- resource/gitlab_project_integration_custom_issue_tracker:  [Rename custom issue tracker integration resource to clarify that it's project-level. The old resource name is now deprecated.](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/a2f4c5d9edec5c9883d84962835477d0b49e0be6) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2510))
- resource/gitlab_project_integration_jenkins:  [Rename jenkins integration resource to clarify that it's project-level. The old resource name is now deprecated.](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/6e31eb3cc23b9b80576d958fc8cd5b3908d0f6a9) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2512))
- resource/gitlab_project_integration_harbor:  [Rename harbor integration resource to clarify that it's project-level. The old resource name is now deprecated.](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/61c37a9f7595aeedef18c63eca08f29012acaaff) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2511))
- resource/gitlab_group_service_account_access_token:  [Add support creating service account tokens with no expiry](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/becf7544b597c9ff5393b919a62003945e790e6c) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2482))
- resource/gitlab_project_job_token_scopes:  [The `enabled` attribute will now attempt to check the instance `enforce_ci_inbound_job_token_scope_enabled` prior to allowing a user to set the value to `false`, and will fail at plan time instead of apply time if the `enabled` setting conflicts with instance settings.](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/f7d11df913b3e6fa59f3b67219561250f4658703) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2530))
- datasource/gitlab_user:  [Add experimental support for `email_exact_match`, which will always return an exact match on the email. This will override the fuzzy matching of the GitLab search API when no users match the given email.](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/2dd44a088abaeda3494c24fd5f8b939dff1a8d73) by @ricardo.bartels ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2362))
- multiple resources:  [Add missing examples to resources](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d853ffe687699c313bf421cdf595b415c821d3bb) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2519))

### DOCUMENTATION (2 changes)

- [Add missing deprecation notices](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/2cd6b09d) ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2745))
- [Ensure deprecation notices come out in the docs](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/6c7f8b79) ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2743))

### BUG FIXES (3 changes)

- resource/gitlab_branch:  [Add warning to use lifecycle ignore_changes for gitlab_branch.ref](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/4e91cf3742610da549b943c6e60c52b96ec62a15) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2542))
- resource/gitlab_project:  [If a project import fails, the specific import error will now be surfaces to the user](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/eb4158fc5ff2e3a94cd2fa5c4205a2a34e079d9a) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2536))
- multiple label resources: [Fixed an issue where using label color names would cause an error](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/b2bc1925d7fa91c767aa3927e7c66d524ae391a7) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2520))

## 18.0.0 (2025-05-16)

### BREAKING CHANGES (20 changes)

- resource/gitlab_repository_file:  [Update `encoding` to be a required field](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/205ab89a82b82bd7164d092ff2dc35a123f7b1b6) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2474))
- resource/gitlab_integration_jira:  [Remove `project_key`, use `project_keys` instead](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/f858d3e2554853a5fe320c8546b64e3d2faa573d) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2475))
- datasource/gitlab_project_issues:  [Update `not_assignee_id`, `not_author_id`, `not_my_reaction_emoji` from a list...](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/81c7e93b6191a822cee66125ee17d00fa22733e4) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2473))
- [Removes resource `gitlab_service_github`. Use `gitlab_integration_github` instead.](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/1bbbda9cc7c3829f60945819845b444a3363d84c) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2451))
- [Remove resource `gitlab_service_emails_on_push`. Use `gitlab_integration_emails_on_push` instead.](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/ae7252907a2eb64230b2989f51bdfdf690cd6771) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2444))
- [Remove `force new` requirement when changing project variable environment...](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/8be83d5c696a2bc6240427326ba8068a90a41802) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2443))
- [Removes resource `gitlab_service_jira`. Use `gitlab_integration_jira` instead.](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/53fe58036dd5db6c3d5a3e19712776338d12606b) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2445))
- [Remove `gitlab_service_external_wiki`. Use `gitlab_integration_external_wiki` instead.](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/a9254bcf717537dce60a61e55bbe89e4da93a73d) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2449))
- resource/gitlab_project:  [Remove field `name_regex`, use `name_regex_delete` instead](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/363212cdc515eb1b534aa4cc7306b13451768d9e) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2450))
- [Remove resource `gitlab_service_pipelines_email`. Use `gitlab_integration_pipelines_email` instead.](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/8ab7bf756d843dbd4992a957685a71bcee10ed07) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2453))
- [Remove conditional check for `report_type` based on 17.2. Attempting to use...](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/4c662401e61a7663d93aa8ab1767e5e311cf9c5a) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2446))
- [Remove `access_level`, use `group_access` instead](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/9e612e4aa9f527fa736855f2f477dbb5e58a13b5) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2448))
- [Removes field `soft_delete` as it was replaced by a normal delete in 14.9....](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/849ebcf92fa30c8f3ae5c9d52658b9a746efde16) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2440))
- [Remove application settings deprecated fields (See MR for details of old vs new fields)](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/7d1869f10dcec4ee1035aba68c7a3c3e50fbb2d4) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2442))
- [Remove fields `extern_uid` and `external_provider` from resource...](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/3fbbb21d0db3825814d10d0300795ae31254b186) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2458))
- resource/gitlab_project:  [Remove build_coverage_regex, simplify squash_option and secret push protection logic](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/7ec1c6828da76b0c691b81184ee06da46f351594) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2441))
- [Remove resource `gitlab_service_custom_issue_tracker`. Use...](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/ea6c3dafc62d7b2000f78efd9a55f2275449a05b) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2456))
- [Remove resource `gitlab_project_compliance_framework`. Use...](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/82de7911526c740c4e93ecb326364a579db9e652) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2457))
- [Remove resource `gitlab_service_microsoft_teams. Use`gitlab_integration_microsoft_teams\` instead.](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/9bb5c48a668e5720f7c5d2a481dbb45672368732) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2452))
- [Breaking change, remove deprecated gitlab_service_slack](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/137e1209ffff8f7e1bafea15a1b2304aec7cc11c) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2454))

### FEATURES (1 change)

- [Add gitlab_integration_redmine resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/34acda4593c55be4815cf789df8a009339a9c42f) by @0oMarko0 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2404))

### IMPROVEMENTS (5 changes)

- resource/gitlab_group:  [Improve top level group note on gitlab_group documentation](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/b813842ee0cd353e71935e5bf8df85634da615c6) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2471))
- resource/gitlab_instance_service_account:  [Add support for `email`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/2ed92748718f4feb929c3fd485811a614966b4ee) by @bas.bremer ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2423))
- [Add `self_rotate` support to tokens. Using `self_rotate` will use the token to...](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/c758798208f0789cee0aa4b94791123886e9ff94) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2428))
- [Update documentation links](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/a9530855a91221ce4ae27d4dcc69805c74f3132c) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2434))
- [Update documentation links](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/9b61261317257cbe8db1fc0d75c68a004bf76fba) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2435))

### BUG FIXES (1 change)

- [Externally revoked Personal, Group, Project, and Service Account Tokens will...](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/a585f01e0a74b6dd3504820fc106f1d0c1e55af3) ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2459))

## 17.11.0 (2025-04-17)

This release was tested against GitLab 17.11, 17.10, and 17.9 for both CE and EE

### FEATURES (1 change)

- resource/gitlab_group_dependency_proxy:  [Adds support for managing the docker hub Group Dependency Proxy](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/cf17cddf5da2310d621db6a7e20a3b9edff21d49) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2418))

### IMPROVEMENTS (9 changes)

- resource/gitlab_project_job_token_scopes:  [Add support for `Enabled`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/08856986d33ea1eec8b93d972c4ede3726d7bbd4) by @qa-andreas-grub ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2422))
- resource/gitlab_group_ldap_link: [Add support for `member_role_id` to support custom roles]() by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2430))
- resource/gitlab_project:  [Add support for ci_id_token_sub_claim_components](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/7c2ac93acfdbc199ca77421a8004310f52bb30d0) by @bakkerduncan ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2367))
- resource/gitlab_project:  [Add ci_delete_pipelines_in_seconds](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/59cd615f91f3fdd627a0e65026b5c6afb97154b9) by @ztzxt ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2391))
- resource/gitlab_project:  [Improved documentation for `squash_option`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/3899c8601f13dc72e824801d94c231383aad3d8c)  @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2431))
- resource/gitlab_integration_jira: [Added deprecation notice for `project_key`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/e1f812e4361e1ca4f1baf1b8d610e4161569f13c) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2426))
- [Add support for new `planner` role to multiple membership resources](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/34d30d81f4a76ddd6089170d0530b87db5148650) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2419))
- [Update documentation URLs for multiple integration resources](gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d9f459c07a26aaf46c40371ab69f2854049f962b) by @@bas.bremer ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2411))
- [Add token descriptions to project, group, and personal access tokens](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/4b8dd0f9fba392c29a4d9a194562324499f48857) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2416))

### BUG FIXES (8 changes)

- resource/gitlab_project_mirror:  [Fixes an issue where `mirror_branch_regex` would cause a perpetual plan](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/255e947781a7096358601f3f79c3b201b75c8596) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2424))
- resource/gitlab_project_variable:  [Fixed an issue where removing project variables outside of TF could break the state file](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/8fc8b3fa729322efceed0cacb7145d7947c09bec) by @jonathand2 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2417))
- resource/gitlab_group_variable:  [Fixed an issue where removing group variables outside of TF could break the state file](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/8fc8b3fa729322efceed0cacb7145d7947c09bec) by @jonathand2 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2417))
- resource/gitlab_group:  [Fix an issue where `membership_lock` was set to false if not specified in the config](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/2d4055b0169b184c4067babe80de9e4cce99c88e) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2406))
- resource/gitlab_group_issue_board:  [Fix an issue with group issue board error handling that would cause the provider to panic](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/6a8e6ce3c09814e185eb9d2f3d15194154b1f47c) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2409))
- resource/gitlab_group_issue_board:  [Added error handling to provide earlier error detection and messaging](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/53539a09ca3c9a60ad8b62b5a54c742ce78f6cf1) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2429))
- resource/gitlab_group_membership:  [Fix an error where expires_at and member_role_id were not computed](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/bf0bc0cf79b0568d2531eafd32725a9259afbc88) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2405))
- resource/gitlab_instance_service_account: [Refactor a system panic that could happen when waiting for delete](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/5dfaddb1b4d738610fc9bc62e4f249fc124f5bd2) by @timofurrer ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2386))

## 17.10.0 (2025-03-20)

This release was tested against GitLab 17.10, 17.9, and 17.8 for both CE and EE

## KNOWN ISSUES (1 change)

- resource/gitlab_project: `restrict_user_defined_variables` will always be set to `true`, even when configured as `false`. This is an upstream API issue that can be tracked [here](https://gitlab.com/gitlab-org/gitlab/-/issues/526130). This will cause an immediate `plan` after `apply` if that attribute is included in the config. Removing the attribute from the config temporarily will prevent this behavior, and the setting may be configured via the API using `ci_variable_override_restriction` attribute instead.

### FEATURES (4 changes)

- resource/gitlab_integration_harbor:  [Add resource for managing project Harbor integrations](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/fb23b2cd01091be1d5527cb795a5ae63909d098e) by @bas.bremer ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2371))
- resource/gitlab_project_target_branch_rule: [Add resource for managing defeault branch target rules for merge requests](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/9b57d1dd8032e5b59b5263e6a339b508dd6978ed) by @kevineor ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2307))
- datasource/gitlab_project_mirror_public_key:  [Add a new data source for retrieving public keys for project mirrors](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/c9738041b2d94286e21ef59c8b59dacf9381d72f) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2373))
- datasource/gitlab_group_access_tokens:  [Add a new data source for retrieving group-level access tokens](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/43fa923d8823deef3d473fa75c0d9c27e3ff28bb) by @jdesnoes ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2341))

### IMPROVEMENTS (12 changes)

- resource/gitlab_group_hook:  [Add missing attributes to group_hook resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/42f0718bfd452fa435295b7854ca0628c3061a49) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2363))
- resource/gitlab_group_service_account_access_token:  [Add support for `expiration_days` in `rotation_config`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/2c5df5cf607105d0c2feda78056607e37515b5a7) by @pguinoiseau ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2326))
- resource/gitlab_user:  [Add support for `force_random_password`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/b12b74b64d5720863e281dc51db5ecef5319186f) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2354))
- resource/gitlab_project_variable: [Add support for `hidden` variables](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/cc9721a2ee3cf126c4038352943c90b08f521005) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2369))
- resource/gitlab_group_share_group:  [Add support for `member_role_id`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/9080be31789a63811113654142dc70c53d8ea2e2) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2344))
- resource/gitlab_project_environment:  [Add `auto_stop_setting` to `gitlab_project_environment`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/c8669f4ca7e59241f21badbd2be4d99001f9bdd3) by @jtymes ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2300))
- resource/gitlab_project_mirror: [Add support for `mirror_branch_regex`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/6fd6a628e8dbf01c93fe26f3359a36ed639def96) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2360))
- resource/gitlab_project_mirror: [Add support for `auth_method`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/c9738041b2d94286e21ef59c8b59dacf9381d72f) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2373))
- resource/gitlab_project: [Add support for `permanently_delete_on_destroy`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/f3523d96438bfe1712dce19f73ef04801b4f8fa5) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2358))
- resource/gitlab_application_settings: [Add support for `lock_memberships_to_ldap`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/c3ab985184d7536d8b34b4bc1a763c058930d3b1) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2359))
- datasource/gitlab_users: [Add support for several new attributes.](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/fde7c9f221526fb1600548aafa0b748deba8d2e9) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2361))
- datasource/gitlab_project_environment: [Add `auto_stop_setting` as a read-only attribute](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/c8669f4ca7e59241f21badbd2be4d99001f9bdd3) by @jtymes ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2300))

### DOCUMENTATION (2 changes)

- [Add missing deprecation notices](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/2cd6b09d) ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2745))
- [Ensure deprecation notices come out in the docs](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/6c7f8b79) ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2743))

### BUG FIXES (3 changes)

- resource/gitlab_value_stream_analytics:  [Update `stages` from an unordered list to an ordered list since order matters in the API](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/7982745332ad8f4b90d1019e6273317e58326230) by @calee1 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2339))
- resource/gitlab_group_membership:  [Fix group membership resource error when user is removed outside of terraform](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/e2ce55c59cf9af30825be8ea8c822097d5716574) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2356))
- resource/gitlab_group_label:  [Fixed an error encountered when upgrading past version 17.5 where an `UpgradeState` function was missing](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/f64becbf07afce3729a31bb05071308a2e1efe3f) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2368))

## 17.9.0 (2025-02-20)

This release was tested against GitLab 17.9, 17.8, and 17.7 for both CE and EE

### KNOWN ISSUES (1 change)

- resource/gitlab_integration_jira: `comment_on_event_enabled` isn't persisting properly to the underlying integration. This appears to be an upstream issue, but can be tracked [here](https://gitlab.com/gitlab-org/gitlab/-/issues/520330). This will cause an immediate `plan` after `apply` if that attribute is included in the config. Removing the attribute from the config temporarily will allow it to be modified via the UI until this issue is resolved.

### FEATURES (3 changes)

- resource/gitlab_project_release:  [Add a new resource for managing project releases](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/93b023aa30ef1038eb8c153f601678aa0fc4f7b1) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2277))
- resource/gitlab_wiki_page:  [Add a new wiki page resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/bb77788364f15abd4140766ef6a0bb97011d9839) by @nursultanryskulov1 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2219))
- datasource/gitlab_instance_service_account:  [Add a new instance service account datasource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/5630deca25de2f741841ed2b9a94a4d163bf06c1) by @ipsavitsky234 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2271))

### IMPROVEMENTS (8 changes)

- resource/gitlab_group_variable:  [Added support for `hidden` variables](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/524765fe53d36fc11ae24bb9dc08c2bbf6f2a077) by @yogeshlonkar ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2237))
- resource/gitlab_member_role:  [Align custom permissions to current API options (adds 5 new permissions to the provider)](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/7ce852f435aba9a64025047835003f5da5771386) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2280))
- resource/gitlab_project_job_token_scope:  [Add support for `groupd_id`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/cd6c9e62237794406e1595d127ae7ed5c0dcbc08) by @dc-tec ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2290))
- resource/gitlab_project_hook:  [Add support for `resource_access_token_events`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/7a124e9ca25204232f5e2288e3f9c3686fcd2c69) by @dc-tec ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2292))
- resource/gitlab_project_membership:  [Add custom role support to project membership via `member_role_id`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/e91dc20a440b699e6ac677397fd398b36f972746) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2272))
- resource/gitlab_instance_service_account:  [Add `gitlab_instance_service_account` documentation](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/136bfbe8e2147f5a0ca97eb12a445013020de64a) by @ipsavitsky234 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2270))
- [Update Documentation Links to align to new API documentation Launch](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/8a550b86f57da691125bc1f1669e43a255912391) by @Taucher2003 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2328))
- [Update the CONTRIBUTING.md docs to fix links and provide better development instructions](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/74dfef50d5c9118f1e673786d69ee9a5027e066e) by @jtymes ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2274))

### BUG FIXES (5 changes)

- resource/gitlab_integration_jira:  [Fix issue where `comment_on_event_enabled` causes a plan after apply when not defined in the config](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/7ced3cb22e9d3d2262e6133bc6024e9e8638c658) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2332))
- resource/gitlab_group_service_account_access_token:  [Fix an error when deleting an expired service account access token using a non-admin user](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/026c696d905c03426545398eba6cacf7621aaa92) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2287))
- resource/gitlab_group_service_account_access_token:  [Fix an error when rotating a service account access token that would cause an invalid `id` attribute](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/537004cef0a1c54aa040f7779e98eddfa5a27e44) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2282))
- resource/gitlab_value_stream_analytics:  [Fix an error with label validation, fixed typo in one event name](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/8a0918901c28ae809ad3943d302df70e0ed58054) by @calee1 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2289))
- datasource/gitlab_group_service_account:  [Set name and username in group service accounts as read-only to align with API](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/698ffdcaaec2a797edc53299134fa98aeee4190e) by @ipsavitsky234 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2286))

### Maintenance (2 changes)

- [Remove documentation related to very old GitLab versions](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/9ec88d9245d220438234920ff91458235a152f73) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2311))
- [Update Documentation to include explicit version support policies](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/39f048e4d796574e5e53a809c4c1148d5554fd2f) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2312))

## 17.8.0 (2025-01-16)

This release was tested against GitLab 17.8, 17.7, and 17.6 for both CE and EE

### BREAKING CHANGES (1 change)

> Note: While we normally attempt to avoid breaking changes until major releases, this change aligns the `gitlab_project_issues` resource to the upstream API. That means that
> if we held off on implementing it, our users could pass in multiple values to several attributes, and the API would ignore all but the first of them. Weighing the breaking change
> against the bad user experience and potential confusion in user `plan` operations, we determined it was better to accept the small breaking change now than hold off another 4 months for 18.0.

- datasource/gitlab_project_issues:  [Update several attributes to support a maximum of 1 item in their list to align to the GitLab API](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/7e4311674bac77d512098077cf8ed2e7958b26dc) by @gitlab-dependency-update-bot ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2255))

### FEATURE (1 change)

- **New Resource** resource/gitlab_value_stream_analytics:  [Adds support managing value stream stages](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/72033f78d1acff93a08a537e0812c68c326c3efe) by @calee1 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2234))

### IMPROVEMENTS (3 changes)

- resource/gitlab_group:  [Add 'owner' support for project creation level](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/910c0ce8275c0f34ec5733c4f3608b1041be44bb) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2253))
- resource/gitlab_group_hook:  [Add a validator to prevent spaces in the URL](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/527fbba6454ef4188a26cffa73e314be61dd219f) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2252))
- resource/gitlab_project_hook: [Add name and description to gitlab_project_hook resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/5d24124412b3f55a9bb707292fc9226a43fe8ea9) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2258))
- datasource/gitlab_project_membership: [Support user_ids attribute](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/45a477ee8f2e20fc2adb9a3fce9dd980021dfd4e) by @timofurrer ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2257))

## 17.7.1 (2025-01-10)

This release was tested against GitLab 17.7, 17.6, and 17.5 for both CE and EE

### BUG FIXES (2 changes)

- resource/gitlab_group_access_token: [Update token deletion logic to include a `revoke` check](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/baccc20ecfea5a137486f6c968d2f2f59ca52240) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2259))
- resource/gitlab_project_access_token: [Update token deletion logic to include a `revoke` check](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/baccc20ecfea5a137486f6c968d2f2f59ca52240) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2259))

## 17.7.0 (2024-12-19)

This release was tested against GitLab 17.7, 17.6, and 17.5 for both CE and EE

### FEATURES (1 change)

- **New Resource** resource/gitlab_instance_service_account:  [Allows managing instance-level service accounts](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/0da40eceb4272d3fb856139198da777d08960711) by @ipsavitsky234 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2220))

### IMPROVEMENTS (2 changes)

- resource/gitlab_integration_jira:  [Align Jira integration resource with the API](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/e3b04f9babac66bc96244d32d79c304e639161cd) by @slaup1 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2221))
- resource/gitlab_project:  [Add support for 'prevent_merge_without_jira_issue'](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/6da24d2c30b017d00f766a6bdb9deb31877be242) by @slaup1 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2223))
- resource/gitlab_branch: [Add support for `keep_on_destroy`, which will preserve a branch when a `destroy` operation is performed](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/3fa3aae0ea19a71354bc7af13196bac4bd7fdd9a) by @jae-sorcero ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2192))

### BUG FIXES (4 changes)

- resource/gitlab_group_service_account_access_token:  [Fixed an issue where revoking a service account token required more permissions than the documentation suggested when using SaaS](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/b4814f9bec3cbe904cc747f98f1d4adcff3691d0) by @u120230 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2240))
- resource/gitlab_group:  [Fixed an issue where older versions of GitLab may fail due to missing `DefaultBranchProtectionDefaults`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/c12242b1c7209cd00db546817a94c72e62ff4d6f) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2228))
- resource/gitlab_application_settings:  [Fixed an issue where `DefaultBranchProtectionDefaults` didn't apply properly](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/0f8c9e14e92adbee43087c483ccc6ecdfafcc35b) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2229))
- resource/gitlab_project: [Fixed an issue where `restrict_user_defined_variables` caused a perpetual plan when not included in the config](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/9a371bb386650a1efd79c6b3d8d9073a9d55e81d) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2243))

## 17.6.1 (2024-11-27)

This release was tested against GitLab 17.6, 17.5, and 17.4 for both CE and EE

### IMPROVEMENTS (1 change)

- resource/gitlab_group_service_account_token: [Add support for `rotation_configuration` with a limited set of attributes](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/7bad2a4bf0fd6e777c2d3598b35d46bc287135fc) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2206))

### BUG FIXES (2 changes)

- resource/gitlab_project_compliance_frameworks: [Fixed an issue where project compliance frameworks didn't delete compliance frameworks properly. Fixed a bug where compliance frameworks weren't set properly on a project where they were removed outside of TF](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/6fe104b21bf5f07aff62b9751fa3d2d66c5ba175) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2214))
- resource/gitlab_group: [Fixed an issue where an `allowed_email_domain_list` added outside of TF would be unset when upgrading the provider to 17.6](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/4b76021b5a0633054eccb5e0b24435cf8dd64a8c) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2217))

## 17.6.0 (2024-11-21)

This release was tested against GitLab 17.6, 17.5, and 17.4 for both CE and EE

### FEATURES (4 changes)

- **New Resource** resource/gitlab_project_compliance_frameworks: [Add new resource `gitlab_project_compliance_frameworks`, allowing managing multiple compliance frameworks on a single project](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/5022e5ee705a1ff926d2391e2e61a6ef3968db5b) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2209))
- **New Datasource** datasource/gitlab_group_billable_member_memberships:  [Add new data source `gitlab_group_billable_member_memberships`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/8cb70059c55bd121df6f84dd9c306b8559303754) by @mdroessler ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2144))
- **New Datasource** datasource/gitlab_project_environments:  [Add new data source `gitlab_project_environments`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/cca616faa31acc2702b9cd873a0e59b79aa00c06) by @ruben.aleman ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2172))
- **New Datasource** data/gitlab_runners:  [Add new data source `gitlab_runners`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/b02e9ee2a0518a6e1b4133824661b9a6ebd221f7) by @ruben.aleman ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2164))

### IMPROVEMENTS (17 changes)

- docs:  [add import block examples to resources](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d350937502c4ee11c8c99ac89e7983bae03cc439) by @ruben.aleman ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2169))
- data/gitlab_project: [Add `ci_pipeline_variables_minimum_role` setting](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/59215d220e064fc9d42d4f579031730e8aaec2bf) by @hfyngvason ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2208))
- data/gitlab_projects: [Add `ci_pipeline_variables_minimum_role` setting](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/59215d220e064fc9d42d4f579031730e8aaec2bf) by @hfyngvason ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2208))
- data/gitlab_metadata: [Add `external_kas_proxy_url` setting](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/ad66d449ab7e6257dc6787d2232cdf80c4b49a9e) by @timofurrer ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2203))
- resource/gitlab_user_runner:  [Add `maintenance_note` setting](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/269371d4c91fc5ec333cd7b596964b63dfa60c70) by @ruben.aleman ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2170))
- resource/gitlab_group: [Add `allowed_email_domains_list` setting](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/34024e7d01d1c8a11f3799416eba64c96653ba75) by @jeremad ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2204))
- resource/gitlab_project: [Add `ci_pipeline_variables_minimum_role` setting](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/59215d220e064fc9d42d4f579031730e8aaec2bf) by @hfyngvason ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2208))
- resource/gitlab_project_environment: [Add support for multiple attributes related to cluster agents](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/ff6c1780c4f168aeb721be188098cdeda0336728) by @timofurrer ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2168))
- resource/gitlab_project_hook:  [Add `custom_headers` support](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/9a396394049d469e06afc43841d85b4fc807fb07) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2166))
- resource/gitlab_group_hook:  [Add `custom_headers` support](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/9a396394049d469e06afc43841d85b4fc807fb07) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2166))
- resource/gitlab_branch_protection:  [Add `deploy_key` support to `allowed_to_push`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/3d988071a93df18d93d9ead00a47bc4bf905fe45) by @nicolas.boussuge.fintech ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2157))
- resource/gitlab_group_security_policy_attachment:  [Update documentation to make usage with compliance frameworks and policies more clear](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/72457495cad307146cb1200318c447a1fb6bbe2a) by @odupre ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2210))
- resource/personal_access_token:  [Remove the "RequiresReplace()" modifier on rotation_config for access tokens](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/399f3c2a067f1e683258820ac88df7abd187e310) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2174))
- resource/project_access_token:  [Remove the "RequiresReplace()" modifier on rotation_config for access tokens](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/399f3c2a067f1e683258820ac88df7abd187e310) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2174))
- resource/group_access_token:  [Remove the "RequiresReplace()" modifier on rotation_config for access tokens](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/399f3c2a067f1e683258820ac88df7abd187e310) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2174))
- resource/gitlab_service_account_access_token:  [Improve example documentation and include better information on required permissions for gitlab.com](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/38b3c7e8b9ad27dd8b9ba452ceb6fd179801e550) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2201))
- resource/gitlab_member_role: [Add documentation examples and import examples](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/93ceb96da2be4e75c15fb5e552106c1aad5c5407) by @john.shimmin ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2186))

### BUG FIXES (8 changes)

- resource/gitlab_group_label:  [Fix an issue where `apply` fails when changing the `name` attribute](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/b6dd163bb62c52c8cad432b92e638220687887a4) by @krzywykrzych ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2200))
- resource/gitlab_application_settings:  [Fix panic when using `valid_runner_registrars`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/55dc97d6ab2308f557595a4d50f3015776006507) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2173))
- resource/gitlab_service_account_access_token:  [Fix an issue where non-admin tokens cannot use the service account access token resource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/20e8244e61544eceacd00be025b2bdd1a6299419) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2189))
- resource/gitlab_service_account_access_token:  [Fix invalid HCL in the example](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/a752175ba841041fd5a8889c072bae569dadaf1b) by @telliffoshea ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2167))
- resource/gitlab_member_role: [Fix an issue where `enabled_permissions` could cause issues due to sorting](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/93ceb96da2be4e75c15fb5e552106c1aad5c5407) by @john.shimmin ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2186))
- resource/gitlab_group_access_token: [Fix an issue where removing `rotation_configuration` after an `apply` operation caused a provider panic](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/40dbca0ff63b6c4639a806a156f201cf3fea202f) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2175))
- resource/gitlab_project_access_token: [Fix an issue where removing `rotation_configuration` after an `apply` operation caused a provider panic](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/40dbca0ff63b6c4639a806a156f201cf3fea202f) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2175))
- resource/gitlab_personal_access_token: [Fix an issue where removing `rotation_configuration` after an `apply` operation caused a provider panic](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/40dbca0ff63b6c4639a806a156f201cf3fea202f) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2175))

## 17.5.0 (2024-10-17)

This release was tested against GitLab 17.5, 17.4, and 17.3 for both CE and EE

### FEATURES (4 changes)

- **New Resource** resource/gitlab_group_service_account: [Allows creating service accounts for a gitlab group](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/a1e1686636ee2d901344163bac22bc032ad52056) by @michal.szczepek ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2122))
- **New Resource** resource/gitlab_group_service_account_token: [Allows creating service account tokens for a service account](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/a1e1686636ee2d901344163bac22bc032ad52056) by @michal.szczepek ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2122))
- **New Datasource** data/gitlab_group_service_account: [Allows creating service accounts for a gitlab group](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/a1e1686636ee2d901344163bac22bc032ad52056) by @michal.szczepek ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2122))
- **New Datasource** data/gitlab_group_provisioned_users: [Allows listing users provisioned by an Identity Provider](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/7daffab21eedd594746671a28becd20adba15f8c) by @nvh04121 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2107))

### IMPROVEMENTS (9 changes)

- provider/gitlab:  [Add support for `headers` to the provider to allow setting custom headers](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/72f1a49dddcaa9ad18a81a604066b9959f565bed) by @ruben.aleman ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2136))
- resource/gitlab_application_settings: [Add support for 20 additional new fields](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/5a6321fb096c80be4319dc29cf2186f66163bd88) by @Jitsusama ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2110))
- resource/gitlab_application_settings: [Add support for 23 (for a total of 43 in 17.5) additional new fields](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/4c07217976e4cebcbda7ee02bbda71a6696e9dac) by @Jitsusama ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2109))
- resource/gitlab_project:  [Support `allow_pipeline_trigger_approve_deployment`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/2497fc45f72577292412a398302b508c357e9a5c) by @loozhengyuan ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2141))
- resource/gitlab_project:  [Support `model_experiments_access_level` and `model_registry_access_level`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/aec6e45be6f6ee687062afa96b8b8b9347540bad) by @jeremad ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2125))
- resource/gitlab_group:  [Add support for specifying the default branch](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/b0983be7c8cec2651af5ce82cdbda1caf5e82c56) by @jae-sorcero ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2155))
- resource/gitlab_group:  [Add `no one` as a valid permissions when using `default_branch_protection_defaults`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/bb0242b353c34907d88e47a418a51404228af7d9) by @jae-sorcero ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2147))
- resource/gitlab_personal_access_token:  [Add support for `rotation_configuration`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/afa261c798635521fd660b04b1a6a7d9100113a7) by @ruben.aleman ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2143))
- data/gitlab_pipeline_schedules:  [Add `id` for each schedule found using the datasource](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/169c4daf5bf51e9f9176ea76c00e518117e0de4e) by @nicolas.boussuge.fintech ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2149))

### BUG FIXES (1 change)

- resource/gitlab_project:  [Only apply `use_custom_template` during creation if the value is `true`. Fixes an issue where using `use_custom_template = false` would cause a 500 error](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/bf658535994f38b8dcf743e2827abe4e3e66e20b) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2140))

## 17.4.0 (2024-09-19)

This release was tested against GitLab 17.4, 17.3, and 17.2 for both CE and EE

### FEATURES (4 changes)

- **New Resource** resource/gitlab_member_role: [Allows creating custom roles at an instance or group level](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/5c4980f0f8320c713ae753d1623fedf1c0499ce9) by @slaup1 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2115))
- **New Resource** resource/user_impersonation_token: [Adds support for generating an impersonation token with an admin user](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/b0008c5ed590b7f6cc1a52928a75a40d3da6c5b2) by @slaup1 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2086))
- **New Datasource** data/gitlab_protected_tag(s): [Two new datasources allow retrieving a single tag or list of tags by project](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/759279ab7d332e827c87588aa708c38019551e6a) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2126))
- **New Datasource** data/gitlab_pipeline_schedule(s): [Two new datasources allow retrieving a single pipeline schedule or list of pipeline scheduled by project](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/65e4bdb59fd877d1bbe796ce2900d335f60baff0) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2075))

### IMPROVEMENTS (12 changes)

- resource/gitlab_group: [Add support for `default_branch_protection_defaults`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d3a97d371b04c67404cd58d9200a4907a0199cbf) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2113))
- resource/gitlab_group: [Add support for `reject_non_dco_commits`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/b9bc021dad13a05d802c8a3c56cbb0b57e5cc5e6) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2105))
- resource/gitlab_project_approval_rule: [Add support for `report_type`, allowing the creation of `Coverage-Check` rules](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/6011774f1ba63c365e7d6dfb21b360e6d5467d08) by @MDeVilliers1 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1913))
- resource/gitlab_group_label: [Update format of the resource ID to allow `name` updates](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/62a853fb14eb6ebea7f31a7504997e8a2068ba47) by @nvh04121 ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2094))
- resource/gitlab_group_label: [Updating `name` no longer forces destroy/creation of the label](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/94f5f9e9d3d389b1d6380ebf659022192a63a45a) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2127)
- resource/gitlab_service_jira: [Aligned fields to upstream API, adding support for 9 new fields](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/f63965d3b5af927f253bb00a29be44e25d6d382c) by @deepflame ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1961)
- resource/gitlab_application_settings: [Add support for 25 new fields](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/233c3888688b3885d1e716830efbe7d6b4daf018) by @Jitsusama ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2108))
- resource/gitlab_project: [Add support for `pre_receive_secret_detection_enabled`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/38717b856f75908646c8b0a6d0484c04929f04a9) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2106))
- resource/gitlab_project: [Add support for `reject_non_dco_commits`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/b9bc021dad13a05d802c8a3c56cbb0b57e5cc5e6) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2105))
- resource/gitlab_project_push_rules: [Add support for `reject_non_dco_commits`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/b9bc021dad13a05d802c8a3c56cbb0b57e5cc5e6) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2105))
- resource/gitlab_user: [Add support for `extern_uid` and `external_provider`](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/bc13a7dd9052e18e8c14beae56eece2dcec13b80) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2097))
- docs/use-case-tech-lead-bootstrapping-small-team: [Added new documentation to the provider with an example of creating a small team using GitLab](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/f90a66f2d288e6556b6174a0f62b35cfb8e2a764) by @Jitsusama ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2112))

### BUG FIXES (2 changes)

- resource/gitlab_user_runner: [Fix an issue where managing an imported runner would fail with an error that `token` was unknown](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/e126dbb7307e2b907b6fd62932d72b33ad788b81) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2114))
- resource/gitlab_personal_access_token: [Fix an issue where tokens with no expiration date encountered a provider error](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/142ce83b0eea8a829c6c7ef04b1bd6b687c0a616) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2104))

## 17.3.1 (2024-08-27)

This release was tested against GitLab 17.3, 17.2, and 17.1 for both CE and EE

### IMPROVEMENTS (1 change)

- [The provider now uses an exponential backoff when no RateLimit-Reset headers are sent from GitLab]() by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2073))

### BUG FIXES (7 changes)

- resource/gitlab_project_access_token: [Fixed an error when applying an update using a plan file that could cause the ID to return an error when rotating](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d0a63fec70fd01d447091bf81138f76692b59c58) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2060))
- resource/gitlab_project_access_token: [Fixed an error when applying an update using a plan from from a previous day to rotate an access token](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d0a63fec70fd01d447091bf81138f76692b59c58) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2060))
- resource/gitlab_group_access_token: [Fixed an error when applying an update using a plan file that could cause the ID to return an error when rotating](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d0a63fec70fd01d447091bf81138f76692b59c58) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2060))
- resource/gitlab_group_access_token: [Fixed an error when applying an update using a plan from from a previous day to rotate an access token](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/d0a63fec70fd01d447091bf81138f76692b59c58) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2060))
- resource/gitlab_group_protected_environment: [Updated documentation for `deploy_access_levels` to be more specific](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/0d01e91b32fadd6980e666b11c877fe97c2ee45a) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2072))
- resource/gitlab_project_protected_environment: [Updated documentation for `deploy_access_levels` to be more specific](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/0d01e91b32fadd6980e666b11c877fe97c2ee45a) by @mness ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2072))
- resource/gitlab_group_saml_link: [Updated documentation for `access_level` to be more descriptive when using custom roles](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/98d0762153fd4ec01d7df62ce5f991bc5b342d82) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2071))

## 17.3.0 (2024-08-15)

This release was tested against GitLab 17.3, 17.2, and 17.1 for both CE and EE

### IMPROVEMENTS (8 changes)

- **New Resource** resource/gitlab_group_security_policy_attachment: [Add new resource for association security policy projects to a group](gitlab-org/terraform-provider-gitlab@fa00e1ec7636dc47b9b4292d164825bf39af0cef) by @PatrickRice ([merge request](gitlab-org/terraform-provider-gitlab!2048))
- **New Datasource** data/gitlab_group_ids: [Add new datasource retrieving group ID, Full Path, or GraphQL ID based on group ID or Url-encoded path](gitlab-org/terraform-provider-gitlab@e0b0f88070caea6592c1983aa7792a77b27e9b88) by @PatrickRice ([merge request](gitlab-org/terraform-provider-gitlab!2057))
- **New Datasource** data/gitlab_project_ids: [Add new datasource retrieving project ID, Full Path, or GraphQL ID based on project ID or Url-encoded path](gitlab-org/terraform-provider-gitlab@e0b0f88070caea6592c1983aa7792a77b27e9b88) by @PatrickRice ([merge request](gitlab-org/terraform-provider-gitlab!2057))
- resource/gitlab_project_job_token_scopes: [Add support for `target_group_ids`, allowing groups to be used in the allow list](gitlab-org/terraform-provider-gitlab@f4246b814952900a5ddfb509ca2c081d47e820e1) by @chapsuK ([merge request](gitlab-org/terraform-provider-gitlab!2040))
- resource/gitlab_group: [Add support for `permanently_remove_on_delete`, allowing groups to be permanently deleted on destroy instead of entering a waiting period](gitlab-org/terraform-provider-gitlab@a0374ef9b9ff87cc9f93a1523fc3bd0998ab0c6f) by @PatrickRice ([merge request](gitlab-org/terraform-provider-gitlab!2044))
- resource/gitlab_application_settings: [Add support for `max_terraform_state_size_bytes`, allowing configuration of terraform state size at an instance level](gitlab-org/terraform-provider-gitlab@d852a3360f034648816969cb3f94e310f6fb74d9) by @christian.affolter ([merge request](gitlab-org/terraform-provider-gitlab!1960))
- resource/gitlab_project_push_rules: [`gitlab_project_push_rules` will now take over ownership of existing push rules, since a default set is created on project creation](gitlab-org/terraform-provider-gitlab@89e32696080ab4647d49cd077f7ffe0a5675766e) by @mness ([merge request](gitlab-org/terraform-provider-gitlab!2046))
- resource/gitlab_project_job_token_scopes: [Added support for `project`, allowing the use of the resource by project ID or url-encoded path](gitlab-org/terraform-provider-gitlab@f040983bed1545fe445d41fb56e36f938cee35de) by @heidi.berry ([merge request](gitlab-org/terraform-provider-gitlab!1981))

### BUG FIXES (4 changes)

- resource/gitlab_group_access_token: [Fix example to use the proper resource](gitlab-org/terraform-provider-gitlab@f20836445c6190feb4dc081eca9f02887b39c205) by @blrz ([merge request](gitlab-org/terraform-provider-gitlab!2050))
- resource/gitlab_group_security_policy_attachment: [Fix example to use the proper resource](gitlab-org/terraform-provider-gitlab@0fe493c436fb7bb333d40c8f5aab8da18f1c272c) by @calebw ([merge request](gitlab-org/terraform-provider-gitlab!2054))
- resource/gitlab_project_security_policy_attachment: [Fix example to use the proper resource](gitlab-org/terraform-provider-gitlab@0fe493c436fb7bb333d40c8f5aab8da18f1c272c) by @calebw ([merge request](gitlab-org/terraform-provider-gitlab!2054))
- resource/gitlab_user_runner: [Fix description to remove typo in `group_type`](gitlab-org/terraform-provider-gitlab@f67c731da1f9fcd102053c047de1455043853291) by @clemenschuaccso ([merge request](gitlab-org/terraform-provider-gitlab!2049))

## 17.2.0 (2024-07-18)

This release was tested against GitLab 17.2, 17.1, and 17.0 for both CE and EE

### BREAKING CHANGES (1 change)

Note: As a security related change, this breaking change is allowed outside a major release. If a non-sensitive token is required for migration purposes users can use the `nonsensitive()` TF function.

- resource/gitlab_cluster_agent_token: [Mark GitLab cluster agent token as sensitive](gitlab-org/terraform-provider-gitlab@1eec1065723f6393a3e5deb45356a47ec27b575e) by @CarbonCollins ([merge request](gitlab-org/terraform-provider-gitlab!2032))

### IMPROVEMENTS (1 change)

- **New Resource** resource/gitlab_project_security_policy_attachment: [Add new resource for associating security policy projects to a project](gitlab-org/terraform-provider-gitlab@3fc5f6c8a9d74f8b034af84a73fb9dcb6d323179) by @PatrickRice ([merge request](gitlab-org/terraform-provider-gitlab!2009))
- resource/gitlab_personal_access_token: [Migrate `gitlab_personal_access_token` from SDK to TF Plugin Framework](gitlab-org/terraform-provider-gitlab@24489118da1ce464994cdfcedecbe804edf65490) by @theipster ([merge request](gitlab-org/terraform-provider-gitlab!2005))

### BUG FIXES (4 changes)

- resource/gitlab_deploy_key: [Fix deploy key documentation reference to point to the correct resource for enabling a pre-existing deploy key](gitlab-org/terraform-provider-gitlab@f8718e66a5608c521009d091761b5577a055e904) by @blrz ([merge request](gitlab-org/terraform-provider-gitlab!2024))
- resource/gitlab_user_runner: [Fix an issue with gitlab_user_runner causing inconsistent TF plans](gitlab-org/terraform-provider-gitlab@a5448baf255134f0d0bff5fe16803ee4cf35ce61) by @PatrickRice ([merge request](gitlab-org/terraform-provider-gitlab!2020))

## 17.1.0 (2024-06-20)

This release was tested against GitLab 17.1, 17.0, and 16.11 for both CE and EE

### DOCUMENTATION (2 changes)

- [Add missing deprecation notices](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/2cd6b09d) ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2745))
- [Ensure deprecation notices come out in the docs](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/commit/6c7f8b79) ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2743))

### BUG FIXES (3 changes)

- resource/gitlab_project_job_token_scopes:  [Correct examples for resource project_job_token_scopes](gitlab-org/terraform-provider-gitlab@3027ed1e0861b405ef81f13b3e58fce5aff96ed2) by @heidi.berry ([merge request](gitlab-org/terraform-provider-gitlab!1968))
- resource/gitlab_group_access_token: [Fix an issue where using access tokens with a `time` provider caused segfaults](gitlab-org/terraform-provider-gitlab@de3b98c0881a8aa8a57ca9ea2ac735230b56f8c2) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1999))
- resource/gitlab_project_access_token: [Fix an issue where using access tokens with a `time` provider caused segfaults](gitlab-org/terraform-provider-gitlab@de3b98c0881a8aa8a57ca9ea2ac735230b56f8c2) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1999))

### IMPROVEMENTS (8 changes)

- **New Resource** resource/gitlab_telegram_integration: [Implement Telegram Integration](gitlab-org/terraform-provider-gitlab@bc5eb7cf0138296aedb6f2559166a95f3f56bf32) by @alxrem ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1963))
- resource/gitlab_group_saml_link: [Add ability to set custom roles on group SAML links](gitlab-org/terraform-provider-gitlab1cd431c8238fc690e04e9625951208693977e2c0) by @heidi.berry ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1949))
- resource/gitlab_integration_slack:  [Add confidential_note_channel to slack integration](gitlab-org/terraform-provider-gitlab@38c49916a0d21151a59de518ca103b1fca3c5d6d) by @0oMarko0 ([merge request](gitlab-org/terraform-provider-gitlab!1988))
- resource/gitlab_personal_access_token:  [Implement manage_runner access token scope](gitlab-org/terraform-provider-gitlab@a5a1c711d0d086a51dfd92fcc751814182e526b8) ([merge request](gitlab-org/terraform-provider-gitlab!1986))
- resource/gitlab_personal_access_token:  [Mark `expires_at` attribute as optional](gitlab-org/terraform-provider-gitlab@7be1aa7f6948552eb2e16331b80c83e3f26eb971) by @erezo9 ([merge request](gitlab-org/terraform-provider-gitlab!1983))
- resource/gitlab_group_access_token: [Fixed several documentation issues with access token resources](gitlab-org/terraform-provider-gitlab@738a1ffb41ad7cfaffa205d0c31f827d9f4e59e8) by @theipster ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2004))
- resource/gitlab_project_access_token: [Fixed several documentation issues with access token resources](gitlab-org/terraform-provider-gitlab@738a1ffb41ad7cfaffa205d0c31f827d9f4e59e8) by @theipster ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/2004))
- resource/gitlab_project: [Update `initialize_with_readme` to add border case documentation](gitlab-org/terraform-provider-gitlab@247453b3e45362c4ef91fa9f537d6de7cf49cbfc) by @PatrickRice ([merge request](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1989))

## 17.0.1 (2024-06-07)

This release was tested against GitLab 17.0, 16.11, and 16.10 for both CE and EE

BUG FIXES:

- Fixed an issue where sensitive tokens were not masked properly in debug log files ([!1997](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1997))

## 17.0.0 (2024-05-16)

This release was tested against GitLab 17.0, 16.11, and 16.10 for both CE and EE

KNOWN ISSUES:

- `gitlab_current_user` returns an empty string for `public_email` ([#6305](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/issues/6305))

BREAKING CHANGES:

- resources/project_protected_environment: Removed support for `required_approval_count` field, use `required_approvals` in `approval_rules` or `deploy_access_level` instead ([!1940](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1940))
- resources/group_protected_environment: Removed support for `required_approval_count` field, use `required_approvals` in `approval_rules` or `deploy_access_level` instead ([!1940](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1940))
- resources/gitlab_group: Removed a version check related to `commit_committer_check` and `reject_unsigned_commits` that would prevent their use in versions prior to GitLab 16.4. If used with versions earlier than 16.4, these attributes will cause an error instead of being excluded. ([!1937](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1937))
- resources/gitlab_group: Removed support for `emails_disabled`, use `emails_enabled` instead ([!1929](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1929))
- resources/gitlab_project: Removed support for `emails_disabled`, use `emails_enabled` instead ([!1929](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1929))
- resources/gitlab_pipeline_schedule: `ref` now requires the full ref instead of allowing the use of the short ref. If you previously used `main`, you now need to use `refs/heads/main` instead, for example ([!1923](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1923))
- resources/gitlab_pipeline_trigger: `token` can no longer be imported. ([!1905](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1905))
- resources/gitlab_pipeline_trigger: Updating the `project` attribute will now force the creation of a new pipeline trigger ([!1905](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1905))
- data/gitlab_group(s): Removed support for `emails_disabled`, use `emails_enabled` instead ([!1929](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1929))
- data/gitlab_project(s): Removed support for `emails_disabled`, use `emails_enabled` instead ([!1929](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1929))
- data/gitlab_project(s): Removed support for `public`, use `visibility` instead ([!1929](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1929))
- `master` is no longer a valid access level on any resource that supports the use of access levels. This impacts the resources listed below. ([!1903](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1903))
  - gitlab_group_access_token
  - gitlab_group_ldap_link
  - gitlab_group_membership
  - gitlab_group_share_group
  - gitlab_project_access_token
  - gitlab_project_membership
  - gitlab_project_share_group

IMPROVEMENTS:

- **New Resource** resource/gitlab_integration_jenkins: Allows managing a project Jenkins integration ([!1919](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1919))
- **New Resource** resource/gitlab_project_push_rules:  Allows managing the lifecycle of push rules on a project ([!1893](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1893))
- **New Resource** resource/gitlab_project_job_token_scopes: This resource sets a strict list of project job token scopes, and removes any job token scopes not managed by the resource. This can be useful to explicitly deny job token scopes on a project. ([!1907](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1907))
- resources/gitlab_pipeline_schedule_variable: Added support for the use of `variable_type` ([!1952](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1952))
- resources/gitlab_group: Added support for the use of `commit_committer_name_check` to the `push_rules` block ([!1937](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1937))
- resources/gitlab_project: Added support for the use of `commit_committer_name_check` to the `push_rules` block ([!1918](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1918))
- resources/gitlab_instance_variable: Added support for the use of `description` ([!1950](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1950))
- resources/gitlab_user_runner: Added example documentation for this resource to make it easier to consume ([!1928](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1928))
- resources/gitlab_application_settings: Add support for `minimum_password_length` to the resource ([!1917](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1917))
- resources/gitlab_personal_access_token: Updated the API used to read personal access token data, which improves performance of this resource in situations where many tokens are being maintained, and improves reliability of the resource in high concurrency situations ([!1908](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1908))
- data/gitlab_instance_variable: Added support for `description` ([!1950](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1950))
- provider: Added documentation that the use of Project Access Tokens or Group Access Tokens may not work with all resources ([!1928](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1928))

BUG FIXES:

- resources/gitlab_pipeline_schedule: Fixed a provider crash in situations where the scheduled pipeline fails to create ([!1899](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1899))
- resources/gitlab_group: Fixed a provider error when attempting to create groups with `push_rules` on GitLab CE where `push_rules` are not supported ([!1891](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1891))
- resources/gitlab_group_access_token: Fixed an issue with token rotation using `rotation_configuration` where tokens wouldn't rotate properly after `expires_at` was stored in state. Added additional debug logging for token rotation. ([!1953](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1953))
- resources/gitlab_group_access_token: Fixed an issue with token rotation where manually managing expiration using `expires_at` would encounter an error after updating `expires_at` twice ([!1916](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1916))
- resources/gitlab_project_access_token: Fixed an issue with token rotation using `rotation_configuration` where tokens wouldn't rotate properly after `expires_at` was stored in state. Added additional debug logging for token rotation. ([!1953](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1953))
- resources/gitlab_project_access_token: Fixed an issue with token rotation where manually managing expiration using `expires_at` would encounter an error after updating `expires_at` twice ([!1916](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1916))
- resources/gitlab_pipeline_trigger: Fixed a bug where applying TF with different users could corrupt the pipeline trigger `token` [!1905](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1905)

## 16.11.0 (2024-04-18)

This release was tested against GitLab 16.9, 16.10, and 16.11 for both CE and EE

IMPROVEMENTS:

- **New Data Source** data/gitlab_compliance_framework: Allows querying Compliance Frameworks to help retrieve the ID for use in downstream resources ([!1880](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1880))
- resources/gitlab_project_access_token: Added support for the use of `rotation_configuration` to automatically rotate tokens periodically. ([!1887](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1887))
- resources/gitlab_project_access_token: Added support for rotating the token by changing the `expires_at` instead of deleting and re-creating the token. ([!1887](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1887))
- resources/gitlab_group_access_token: Added support for the use of `rotation_configuration` to automatically rotate tokens periodically. ([!1887](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1887))
- resources/gitlab_group_access_token: Added support for rotating the token by changing the `expires_at` instead of deleting and re-creating the token. ([!1887](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1887))
- resources/gitlab_project_access_token: Added support for new token scopes related to AI, k8s, and observability ([!1878](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1878))
- resources/gitlab_group_access_token: Added support for new token scopes related to AI, k8s, and observability ([!1878](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1878))
- resources/gitlab_project: Added support for `emails_enabled` and deprecated support for `emails_disabled`, which will be removed in 17.0 ([!1881](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1881))
- resources/gitlab_project_protected_environment: Added support for `group_inheritance_type` ([!1855](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1855))
- resources/gitlab_group_protected_environment: Added support for `group_inheritance_type` ([!1855](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1855))
- resources/gitlab_project_hook: Added support for `custom_webhook_template` ([!1862](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1862))
- resources/gitlab_group_hook: Added support for `custom_webhook_template` ([!1862](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1862))
- resources/gitlab_group_membership: Added support for `member_role_id`, enabling the use of a custom role when assigning users to a group ([!1809](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1809))
- data/gitlab_project_hook(s): Added support for `custom_webhook_template` ([!1862](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1862))
- data/gitlab_group_hook(s): Added support for `custom_webhook_template` ([!1862](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1862))

BUG FIXES:

- resource/gitlab_project_hook: Fixed an issue where changing the `project` value didn't force a new resource ([!1871](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1871))

## 16.10.0 (2024-03-21)

This release was tested against GitLab 16.8, 16.9, and 16.10 for both CE and EE

NOTES:

- scripts/gitlab.rb has been updated for local development to set the license mode and customer portal URL for testing. If you're using a personal license for local development, you may need to update this file temporarily to run EE locally. ([!1861](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1861))

IMPROVEMENTS:

- **New Data Source** datasource/gitlab_release: Allows querying a GitLab Release by project and tag name to get release information or assets ([!1851](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1851))

BUG FIXES:

- resources/gitlab_project_level_mr_approvals: fixed a documentation issue with the use of `merge_requests_disable_committers_approval` ([!1864](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1864))
- resources/gitlab_group_ldap_link: fixed an issue where deleting the group associated to an LDAP link would result in a TF state that required manual intervention. Using a value of `true` with the `force` attribute will now remove the LDAP link from state when the group is deleted. ([!1842](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1842))
- resources/gitlab_cluster_agent: fixed the example documentation to show the file contents as encoded ([!1852](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1852))
- resources/gitlab_pipeline_schedule: fixed a potential panic on the provider that could occur when there was an error editing the pipeline schedule ([!1847](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1847))

## 16.9.1 (2024-02-15)

This release was tested against GitLab 16.7, 16.8, and 16.9 for both CE and EE

BUG FIXES:

- Fixed a Go version mismatch when using `goreleaser` that prevented v16.9.0 from being published properly ([!1839](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1839))

## 16.9.0 (2024-02-15)

This release was tested against GitLab 16.7, 16.8, and 16.9 for both CE and EE

IMPROVEMENTS:

- resource/gitlab_project_variable: added support for `description` ([!1827](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1827))
- resource/gitlab_group_variable: added support for `description` ([!1827](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1827))
- resource/gitlab_project: added support for `ci_restrict_pipeline_cancellation_role` ([!1825](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1825))
- datasource/gitlab_project_variable: added support for `description` ([!1827](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1827))
- datasource/gitlab_project_variables: added support for `description` ([!1827](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1827))
- datasource/gitlab_group_variable: added support for `description` ([!1827](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1827))
- datasource/gitlab_group_variables: added support for `description` ([!1827](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1827))
- datasource/gitlab_project: added support for `ci_restrict_pipeline_cancellation_role` ([!1825](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1825))
- datasource/gitlab_projects: added support for `ci_restrict_pipeline_cancellation_role` ([!1825](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1825))

BUG FIXES:

- resource/gitlab_project_protected_environment: Fixed an issue where using characters in the project name that required encoding (such as "/") would cause an error ([!1835](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1835))
- resource/application_settings: Fixed an issue where elasticsearch namespace and project IDs accepted a list of strings instead of a list of integers. Providing a list of integers would cause a provider error, rendering the attributes unusable. ([!1824](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1824))

## 16.8.1 (2024-01-24)

This release was tested against GitLab 16.6, 16.7, and 16.8 for both CE and EE

BUG FIXES:

- resource/gitlab_compliance_framework: Improved permissions-based error handling for the resource, so permissions errors don't result in a "provider error" warning ([!6193](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/issues/6193))
- resource/gitlab_pipeline_schedule: Fixed an issue with `take_ownership = true` where the ownership would only be updated when a separate attribute change was identified. The provider will now always assume ownership even if no other changes are identified ([!1765](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1765))

## 16.8.0 (2024-01-18)

This release was tested against GitLab 16.6, 16.7, and 16.8 for both CE and EE

BREAKING CHANGE:

- gitlab_application_settings: Removed support for `delayed_group_deletion` and `delayed_project_deletion`, which haven't been supported since GitLab 16.0 ([!1799](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1799))

IMPROVEMENTS:

- **New Resource** `gitlab_global_level_notifications` allows managing global notifications for the user ([!1801](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1801))
- resource/gitlab_project: Added support for the `timeouts` block, to allow configurable timeouts for creating projects ([!1797](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1797))
- resource/gitlab_application_settings: Added support for `housekeeping_optimize_repository_period`, and updated the description of `housekeeping_enabled` to be more descriptive of what fields were required for a successful apply ([!1777](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1777))
- datasource/gitlab_project: Added support for `shared_with_groups` which includes groups that are shared with the project ([!1795](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1795))
- datasource/gitlab_group: Added support for `shared_with_groups` which includes groups that are shared with the group ([!1769](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1769))
- datasource/gitlab_user: Added support for the `is_bot` attribute ([!1798](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1798))
- datasource/gitlab_users: Added support for the `is_bot` attribute ([!1798](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1798))

BUG FIXES:

- resource/gitlab_pipeline_schedule_variable: Fixed an issue where deleting the pipeline associated to the variable outside of terraform would cause the resource to be stuck in an error state ([!1796](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1796))
- resource/gitlab_project_hook: Fixed an issue where changing the URL of a webhook would delete the associated `token`. Changing the URL will now force a new webhook to be created ([!1794](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1794))

## 16.7.0 (2024-01-08)

This release was tested against GitLab 16.5, 16.6, and 16.7 for both CE and EE

DEPRECATION:

- This release updates the recommended Terraform version for this Provider from 1.0.0 to 1.4.0, and updates the version of Terraform we use for CI/CD to 1.4.0 as a result. This is related to a bug that was fixed in Terraform 1.4.0 related to how complex objects are compared. Without using Terraform 1.4.0, the provider cannot guarantee that plan output using nested objects is the same every time. Prior versions will likely still result in a successul plan and apply, but we will ask you to update prior to assisting with issue triage.

IMPROVEMENTS:

- resource/gitlab_branch_protection: Updating `allowed_to_push` will no longer destroy and re-create branch protection, it will instead update it in-place ([!1593](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1593))
- resource/gitlab_group_issue_board: Issue boards now supports the use of scoped labels, and label position can be explicitly configured ([!1771](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1771))
- resource/gitlab_project: Add support for `group_runners_enabled` ([!1735](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1735))
- datasource/gitlab_group: Groups with many projects will now be retrieved significantly faster ([!1770](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1770))
- datasource/gitlab_project: Add support for `group_runners_enabled` ([!1735](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1735))

BUG FIXES:

- resource/gitlab_pipeline_schedule: Fixed an issue where a pipeline schedule with no owner could cause a provider panic ([!1762](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1762))
- resource/gitlab_group_ldap_link: Fixed an issue with `force` that could cause an error when attempting to delete an ldap link ([!1757](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1757))

## 16.6.0 (2023-11-16)

This release was tested against GitLab 16.4, 16.5, and 16.6 for both CE and EE

KNOWN ISSUES:

- Attempting to use the `gitlab_users` datasource with `sort` will not return users in the specified sort order when used with GitLab 16.6.0, as GitLab 16.6.0 uses relevancy sorting and ignores `sort`. This will be resolved with GitLab 16.6.1.

IMPROVEMENTS:

- **New Resource:** `gitlab_project_level_notifications` allows managing notification events for project ([!1715](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1715))
- resource/gitlab_project_approval_rule: added support for `applies_to_all_protected_branches` ([!1755](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1755))
- resource/gitlab_pipeline_schedule: added support for `take_ownership`, which will take ownership of the pipeline schedule prior to attempting an update ([!1745](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1745))
- resource/gitlab_group: added support for `push_rules` ([!1730](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1730))

BUG FIXES:

- resource/gitlab_user_runner: Fixed an issue where not including `maximum_timeout` could cause an issue when updating the runner ([!1758](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1758))
- datasource/gitlab_user: When using `email`, the the data source will now return the first user returned from the API instead of encountering an error when more than one is identified. When used with GitLab 16.6.0, this will always be the exact match if an exact match is available. ([!1743](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1743))

## 16.5.0 (2023-10-22)

This release was tested against GitLab 16.3, 16.4, and 16.5 for both CE and EE

IMPROVEMENTS:

- **New Resource:** `gitlab_group_protected_environment` allows managing group-level protected environments ([!1707](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1707))
- resource/gitlab_user_sshkey: Added support for creating an SSH key for the current user by making `user_id` optional ([!1726](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1726))
- resource/gitlab_group: Added support for managing the `shared_runners_setting` attribute ([!1710](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1710))
- resource/gitlab_project: Added support for creating an empty repository using the `empty_repo` attribute ([!1713](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1713))
- resource/gitlab_project: Added support for the `public_jobs` attribute, deprecating the old `public_builds` attribute ([!1700](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1700))
- datasource/gitlab_project: Added support for reading the `empty_repo` attribute ([!1713](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1713))
- datasource/gitlab_projects: Added support for reading the `empty_repo` attribute ([!1713](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1713))
- datasource/gitlab_group: Added support for reading the `shared_runner_setting` attribute ([!1717](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1717))
- datasource/gitlab_groups: Added support for reading the `shared_runner_setting` attribute ([!1717](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1717))
- datasource/gitlab_group_subgroups: Added support for reading the `shared_runner_setting` attribute ([!1719](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1719))

BUG FIXES:

- resource/gitlab_group: Removed "default" hints in the documentation, since defaults can be changed by admins in some cases ([!1696](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1696))
- resource/gitlab_group_ldap_link: Fixed an issue where changing CN or Filter didn't force a new resource ([!1729](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1729))
- resource/gitlab_project: Fixed an issue where the documentation didn't contain valid values for several fields ([!1714](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1714))
- resource/gitlab_tag_protection: Fix d an issue where the resource read the wrong `create_access_level` when using `no one` ([!1694](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1694))

## 16.4.1 (2023-09-25)

This release was tested against GitLab 16.2, 16.3, and 16.4 for both CE and EE

BUG FIXES:

- resource/gitlab_project_protected_environment: Fix segfault when using `for_each` for `deploy_access_levels` when `approval_rules` are not specified ([!1699](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1699))

## 16.4.0 (2023-09-22)

This release was tested against GitLab 16.2, 16.3, and 16.4 for both CE and EE

BREAKING CHANGES:

This breaking change was made early for security reasons. If a configuration relies on the value being non-sensitive,
users can use the [`nonsensitive()`](https://developer.hashicorp.com/terraform/language/functions/nonsensitive) function
in Terraform.

- resource/gitlab_user_runner: `token` is now marked as sensitive ([!1688](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1688))

IMPROVEMENTS:

- resource/gitlab_project_mirror: Updated documentation to include a warning about `keep_divergent_refs` default value ([!1691](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1691))
- resource/gitlab_project_protected_environment: Add support for `approval_rules` ([!1679](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1679))
- resource/gitlab_group_access_token: Add support for the `create_runner` scope ([!1675](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1675))
- resource/gitlab_personal_access_token: Add support for the `create_runner` scope ([!1675](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1675))
- resource/gitlab_project_access_token: Add support for the `create_runner` scope ([!1675](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1675))

BUG FIXES:

- resource/gitlab_branch: No longer returns an error when the branch is missing during a destroy ([!1690](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1690))
- datasource/gitlab_cluster_agents: Fixed an issue where `agent_id` was always `0` ([!1677](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1677))
- datasource/gitlab_group_subgroups: Fixed an issue where the data source returned a maximum of 20 subgroups ([!1689](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1689))

## 16.3.0 (2023-08-22)

This release was tested against GitLab 16.0, 16.1, and 16.2 for both CE and EE

IMPROVEMENTS:

- **New Resource:** `gitlab_user_runner` allows managing runners using the new runner flow without using a registration token ([!1618](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1618))
- **New Resource:** `gitlab_group_epic_board` allows managing epic boards for groups ([!1658](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1658))
- **New Resource:** `gitlab_project_job_token_allow` allows managing the inbound allow list for a project when using Job Tokens ([!1631](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1631))
- resource/repository_file: Add the ability to specify a different commit message for Create/Update/Delete operation ([!1629](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1629))
- resource/gitlab_project_level_mr_approvals: Add support for `selective_code_owner_removals` ([!1641](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1641))
- resource/gitlab_group: Add support for `wiki_access_level` ([!1656](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1656))
- resource/gitlab_group_badge: Add support for `name` ([!1655](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1655))
- datasource/gitlab_group: Add support for `wiki_access_level` ([!1656](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1656))
- datasource/gitlab_groups: Add support for `wiki_access_level` ([!1656](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1656))

BUG FIXES:

- resource/gitlab_group_access_token: Require the `expires_at` attribute ([!1661](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1661))
- resource/gitlab_personal_access_token: Require the `expires_at` attribute ([!1661](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1661))
- resource/gitlab_project_access_token: Require the `expires_at` attribute ([!1661](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1661))
- resource/gitlab_pipeline_schedule_variable: Fix several spelling errors in the documentation that would make examples non-functional ([!1647](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1647))

## 16.2.0 (2023-07-22)

This release was tested against GitLab 15.11, 16.0 and 16.1 for both CE and EE.

IMPROVEMENTS:

- **New Resource:** `gitlab_project_compliance_framework` ([!1616](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1616))
- **New Resource:** `gitlab_compliance_framework` ([!1599](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1599))
- resource/gitlab_group_badge: Improve examples to contain common badges ([!1627](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1627))
- resource/branch_protection: Add support for `admin` as a value for `unprotect_access_level` ([!1626](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1626))
- datasource/gitlab_groups: Add `top_level_only` support ([!1606](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1606))
- datasource/gitlab_project: Add `topic` support ([!1610](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1610))

BUG FIXES:

- resource/gitlab_application_settings: Fix documentation to list the correct `import_sources` ([!1638](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1638))
- resource/gitlab_project: Previously, `name_regex_delete` was improperly deprecated. Remove deprecation notice, and add notice to `name_regex`, which is the proper field ([!1600](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1600))
- resource/gitlab_repository_file: Fix an issue where updating a repository file when using the `text` encoding returned a base64 encoding error ([!1642](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1642))

## 16.1.1 (2023-07-17)

This release was tested against GitLab 15.11, 16.0 and 16.1 for both CE and EE.

IMRPOVEMENTS:

- resource/gitlab_repository_file: Support the use of the `encoding` parameter. This allows using `text` encoding, which re-introduces the ability to have plaintext comparisons during a plan operation ([!1633](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1633))

## 16.1.0 (2023-06-22)

This release was tested against GitLab 15.11, 16.0 and 16.1 for both CE and EE.

IMRPOVEMENTS:

- resource/gitlab_tag_protection: Support `allowed_to_create` attribute ([!1549](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1549))

BUG FIXES:

- resource/gitlab_deploy_token: Fix dynamic `username` attribute reading after creation ([!1569](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1569))
- resource/gitlab_branch_protection: Remove unsupported `no one` value for `unprotect_access_level` ([!1594](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1594))
- resource/gitlab_project: Fix deprecation of `name_regex` attribute ([!1600](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1600))

MISC:

- Added a new guide for how to contribute a new resource from scratch ([!1487](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1487))

## 16.0.3 (2023-05-24)

This release was tested against GitLab 15.10, 15.11 and 16.0 for both CE and EE.

BREAKING CHANGES:

Since this is a bug fix release for a major release with breaking changes you may
want to follow the [Terraform GitLab Provider Version 16.0 Upgrade Guide](https://registry.terraform.io/providers/gitlabhq/gitlab/latest/docs/guides/version-16.0-upgrade) for details.

BUG FIXES:

- resource/gitlab_group_ldap_link: Fix state migration for `group_id` to `group`

## 16.0.2 (2023-05-23)

This release was tested against GitLab 15.10, 15.11 and 16.0 for both CE and EE.

BREAKING CHANGES:

Since this is a bug fix release for a major release with breaking changes you may
want to follow the [Terraform GitLab Provider Version 16.0 Upgrade Guide](https://registry.terraform.io/providers/gitlabhq/gitlab/latest/docs/guides/version-16.0-upgrade) for details.

BUG FIXES:

- resource/gitlab_project_level_mr_approvals: Fix state migration for `project_id` to `project` when already on v16
- resource/gitlab_project_freeze_period: Fix state migration for `project_id` to `project` when already on v16
- resource/gitlab_project_membership: Fix state migration for `project_id` to `project` when already on v16
- resource/gitlab_project_share_group: Fix state migration for `project_id` to `project` when already on v16

## 16.0.1 (2023-05-23)

This release was tested against GitLab 15.10, 15.11 and 16.0 for both CE and EE.

BREAKING CHANGES:

Since this is a bug fix release for a major release with breaking changes you may
want to follow the [Terraform GitLab Provider Version 16.0 Upgrade Guide](https://registry.terraform.io/providers/gitlabhq/gitlab/latest/docs/guides/version-16.0-upgrade) for details.

BUG FIXES:

- resource/gitlab_pipeline_schedule_variable: Fix panic when `pipeline_schedule_id` is a `float64` in state
- resource/gitlab_project_variable: Fix panic when upgrading from a state that was created prior to GitLab 13.4
- resource/gitlab_project_level_mr_approvals: Add state migration for `project_id` to `project`
- resource/gitlab_project_freeze_period: Add state migration for `project_id` to `project`
- resource/gitlab_project_membership: Add state migration for `project_id` to `project`
- resource/gitlab_project_share_group: Add state migration for `project_id` to `project`
- resource/gitlab_project_access_token: Mark `expires_at` as computed
- resource/gitlab_group_access_token: Mark `expires_at` as computed

## 16.0.0 (2023-05-22)

- This release was tested against GitLab 15.10, 15.11 and 16.0 for both CE and EE.
- **Note:** this is a major release and breaks some interfaces in resources and data sources of
  this provider, but also drops support for older GitLab versions.

BREAKING CHANGES:

See [Terraform GitLab Provider Version 16.0 Upgrade Guide](https://registry.terraform.io/providers/gitlabhq/gitlab/latest/docs/guides/version-16.0-upgrade) for details.

BREAKING CHANGES:

- resource/gitlab_instance_variable: Change `value` attribute to non-sensitive ([!1521](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1521))
- resource/gitlab_group_variable: Change `value` attribute to non-sensitive ([!1521](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1521))
- resource/gitlab_project_variable: Change `value` attribute to non-sensitive ([!1521](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1521))
- resource/gitlab_deploy_token: Change resource id format to `<token-type>:<type-id>:<token-id>` ([!1523](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1523))
- resource/gitlab_deploy_key: Change resource id format to `<project>:<key-id>` ([!1522](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1522))
- resource/gitlab_project_hook: Change resource id format to `<project>:<hook-id>` ([!1483](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1483))
- resource/gitlab_group_label: Change resource id format to `<group>:<label-name>` ([!1525](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1525))
- resource/gitlab_label: Rename resource to `gitlab_project_label` ([!1526](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1526))
- resource/gitlab_project_label: Change resource id format to `<project>:<label-name>` ([!1526](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1526))
- resource/gitlab_managed_license: Remove resource ([!1512](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1512))
- resource/gitlab_pipeline_schedule_variable: Change resource id format to `<project>:<schedule-id>:<variable-id>` ([!1529](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1529))
- resource/gitlab_repository_file: Remove support for auto-encoding logic ([!1530](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1530))
- resource/gitlab_group_ldap_link: Change resource id format to `<group>:<provider>:[cn]:[filter]` ([!1527](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1527))
- resource/gitlab_group_ldap_link: Rename `group_id` attribute to `group` ([!1532](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1532))
- resource/gitlab_service_*: Rename `gitlab_service_*` resources to `gitlab_integration_*` ([!1534](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1534))
- resource/gitlab_project: Remove `operations_access_level` ([!1548](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1548))
- datasource/gitlab_project: Remove `operations_access_level` ([!1548](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1548))
- datasource/gitlab_projects: Remove `operations_access_level` ([!1548](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1548))
- resource/gitlab_pipeline_trigger: Change resource id format to `<project>:<trigger-id>` ([!1551](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1551))
- resource/gitlab_pipeline_schedule: Change resource id format to `<project>:<schedule-id>` ([!1551](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1551))
- resource/gitlab_project_freeze_period: Change `project_id` attribute to `project` ([!1553](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1553))
- resource/gitlab_project_level_mr_approvals: Change `project_id` attribute to `project` ([!1553](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1553))
- resource/gitlab_project_membership: Change `project_id` attribute to `project` ([!1553](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1553))
- resource/gitlab_project_share_group: Change `project_id` attribute to `project` ([!1553](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1553))
- resource/gitlab_project_access_token: Require `expires_at` attribute ([!1557](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1557))

FEATURES:

- resource/gitlab_instance_variable: Support `raw` attribute ([!1533](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1533))
- resource/gitlab_group_variable: Support `raw` attribute ([!1533](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1533))
- resource/gitlab_project_variable: Support `raw` attribute ([!1533](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1533))
- datasource/gitlab_instance_variable: Support `raw` attribute ([!1533](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1533))
- datasource/gitlab_group_variable: Support `raw` attribute ([!1533](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1533))
- datasource/gitlab_project_variable: Support `raw` attribute ([!1533](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1533))

IMPROVEMENTS:

- resource/gitlab_project_environment: Wait for environment to stop before deleting it ([!1509](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1509))

## 15.11.0 (2023-04-22)

This release was tested against GitLab 15.9, 15.10 and 15.11 for both CE and EE.

BREAKING CHANGES:

- resource/gitlab_project: Remove specialized branch protection logic for GitLab prior to 14.11 ([!1486](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1486))

IMPROVEMENTS:

- resource/gitlab_application_settings: Support `can_create_group` attribute ([!1484](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1484))
- resource/gitlab_project: Support `keep_latest_artifact` attribute ([!1506](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1506))
- resource/gitlab_group_subgroups: Support `skip_groups` attribute ([!1516](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1516))
- datasource/gitlab_project: Support `keep_latest_artifact` attribute ([!1506](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1506))
- datasource/gitlab_projects: Support `keep_latest_artifact` attribute ([!1506](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1506))

BUG FIXES:

- resource/gitlab_project: Fix waiting when `skip_wait_for_default_branch_protection` is disabled ([!1489](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1489))
- resource/gitlab_group_ldap_link: Fix re-creating LDAP link if it was removed out of bounds ([!1495](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1495))
- resource/gitlab_runner: Fix plan for `tags` attribute to make it order independent ([!1492](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1492))

## 15.10.0 (2023-03-22)

This release was tested against GitLab 15.8, 15.9 and 15.10 for both CE and EE.

FEATURES:

- **New Resource:** `gitlab_application` ([#1436](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1436))
- **New Resource:** `gitlab_service_custom_issue_tracker` ([#1459](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1459))

IMPROVEMENTS:

- resource/gitlab_personal_access_token: Support `admin_mode` as value in the `scopes` attribute ([#1456](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1456))
- resource/gitlab_group: Remove explicit attribute defaults. This solves an issue where newly imported resources may have plan changes for default attributes. In some cases, the new API-based default values are more permissive than the old provider-based defaults. See The linked MR for details. ([#1479](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1479))
- resource/gitlab_repository_file: Add validator to avoid leading `/` and `./` in path ([#1472](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1472))
- resource/gitlab_project: Deprecate the `name_regex_delete` in favor of the `name_regex` attribute ([#1466](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1466))
- resource/gitlab_project: Support `environments_access_level` attribute ([#1469](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1469))
- resource/gitlab_project: Support `feature_flags_access_level` attribute ([#1469](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1469))
- resource/gitlab_project: Support `infrastructure_access_level` attribute ([#1469](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1469))
- resource/gitlab_project: Support `monitor_access_level` attribute ([#1469](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1469))
- resource/gitlab_project: Support `release_access_level` attribute ([#1469](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1469))
- datasource/gitlab_project: Mark `runners_token` as sensitive ([#1461](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1461))
- datasource/gitlab_project: Support `environments_access_level` attribute ([#1469](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1469))
- datasource/gitlab_project: Support `feature_flags_access_level` attribute ([#1469](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1469))
- datasource/gitlab_project: Support `infrastructure_access_level` attribute ([#1469](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1469))
- datasource/gitlab_project: Support `monitor_access_level` attribute ([#1469](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1469))
- datasource/gitlab_project: Support `release_access_level` attribute ([#1469](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1469))
- datasource/gitlab_projects: Support `environments_access_level` attribute ([#1469](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1469))
- datasource/gitlab_projects: Support `feature_flags_access_level` attribute ([#1469](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1469))
- datasource/gitlab_projects: Support `infrastructure_access_level` attribute ([#1469](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1469))
- datasource/gitlab_projects: Support `monitor_access_level` attribute ([#1469](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1469))
- datasource/gitlab_projects: Support `release_access_level` attribute ([#1469](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1469))

BUG FIXES:

- resource/gitlab_project: Add validator to the `id` attribute to prevent misuse ([#1476](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1476))
- resource/gitlab_group: Wait for the group to be fully created and functional ([#1465](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1465))
- resource/gitlab_service_slack: Fix perpetual diff in `webhook` attribute due to upstream API deprecation ([#1470](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1470))
- resource/gitlab_service_microsoft_teams: Fix perpetual diff in `webhook` attribute due to upstream API deprecation ([#1470](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1470))

## 15.9.0 (2023-02-22)

This release was tested against GitLab 15.7, 15.8 and 15.9 for both CE and EE.

FEATURES:

- **New Resource:** `gitlab_pages_domain` ([#1419](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1419))

IMPROVEMENTS:

- provider: Support `GITLAB_EARLY_AUTH_CHECK` environment variable as default for the `early_auth_check` provider attribute ([#1455](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1455))
- resource/gitlab_project: Support public and private repositories in `import_url` for imports and pull mirrors ([#1452](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1452))

BUG FIXES:

- resource/gitlab_application_settings: Support `"nil"` for `enabled_git_protocols` to disable it ([#1457](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1457))
- resource/gitlab_repository_file: Handle `404`s when `overwrite_on_create` is `true` ([#1433](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1433))
- datasource/gitlab_project: Don't get `push_rules` when user does not have permissions for it ([#1450](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1450))

## 15.8.0 (2023-01-22)

This release was tested against GitLab 15.6, 15.7 and 15.8 for both CE and EE.

FEATURES:

- provider: mask `token` in provider logs ([#1394](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1394))

IMPROVEMENTS:

- resource/gitlab_project: Add `ip_restriction_ranges` attribute ([#1392](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1392))
- datasource/gitlab_group_membership: Add `inherited` attribute to include inherited memberships ([#1402](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1402))

BUG FIXES:

- provider: Fix `early_auth_check` always set to `true` ([#1414](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1414))
- resource/gitlab_project_share_group: Fix refreshing shared groups of a project ([#1412](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1412))
- resource/gitlab_project_protected_environment: Fix perpetual diffs of `deploy_access_levels` ([#1421](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1421))
- resource/gitlab_project_approval_rule: auto-import default `any_approver` rule during create ([#1425](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1425))
- resource/gitlab_group: Mark `shared_runners_minutes_limit` and `extra_shared_runners_minutes_limit` as `Computed` ([#1423](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1423))
- datasource/gitlab_projects: Support validation for all valid `order_by` values ([#1429](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1429))

## 15.7.1 (2022-12-23)

This release was tested against GitLab 15.5, 15.6 and 15.7 for both CE and EE.

BUG FIXES:

- provider: default to `gitlab.com` as base URL if it is not provided ([#1400](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1400))

## 15.7.0 (2022-12-22)

- This release was tested against GitLab 15.5, 15.6 and 15.7 for both CE and EE.
- This is the first release aligned with GitLab. See [#1331](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/issues/1331).

BREAKING CHANGES:

See [Terraform GitLab Provider Version 15.7 Upgrade Guide](https://registry.terraform.io/providers/gitlabhq/gitlab/latest/docs/guides/version-15.7-upgrade) for details.

- Require at least Terraform 1.0 and Terraform Protocol Version 6 ([#1336](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1336))
- Provider `token` argument has changed to `sensitive` ([#1385](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1385))

FEATURES:

- resource/gitlab_project: Support forking a project ([#1377](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1377))
- resource/gitlab_project: Support avatars ([#1387](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1387))
- resource/gitlab_group: Support avatars ([#1387](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1387))
- **New Data Source**: `gitlab_metadata` ([#1355](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1355))

IMPROVEMENTS:

- resource/gitlab_project: Add `ci_separated_caches` attribute ([#1320](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1320))
- datasource/gitlab_project: Add `ci_separated_catches` attribute ([#1320](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1320))
- resource/gitlab_project: Rely on API defaults to only send minimal requests ([#1376](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1376))
- resource/gitlab_project: Add `restrict_user_defined_variables` attribute ([#1372](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1372))
- resource/gitlab_repository_file: Add `overwrite_on_create` attribute ([#1374](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1374))

BUG FIXES:

- resource/gitlab_user: Fix suppress logic for `skip_confirmation` attribute ([#1375](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1375))
- resource/gitlab_project: Fix disabling `container_expiration_policy` ([#1386](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1386))

## 3.20.0 (2022-11-25)

This release was tested against GitLab 15.4, 15.5 and 15.6 for both CE and EE.

FEATURES:

- **New Data Source:** `gitlab_groups` ([#1252](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1252))
- **New Data Source:** `gitlab_group_subgroups` ([#1280](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1280))
- **New Data Source:** `gitlab_user_sshkeys` ([#1296](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1296))

IMPROVEMENTS:

- resource/gitlab_project: deprecate `pipelines_enabled` and remove default ([#1357](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1357))
- resource/gitlab_project_access_token: Support `read_registry` and `write_registry` as valid scopes ([#1289](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1289))
- resource/gitlab_application_settings: Add `group_owners_can_manage_default_branch_protection` attribute ([#1334](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1334))
- resource/gitlab_user: Suppress undesired diff for `skip_confirmation` attribute ([#1339](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1339))
- resource/gitlab_group: Add `extra_shared_runners_minutes_limit` attribute ([#1232](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1232))
- resource/gitlab_group: Add `membership_lock` attribute ([#1232](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1232))
- resource/gitlab_group: Add `shared_runners_minutes_limit` attribute ([#1232](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1232))
- datasource/gitlab_group: Add `extra_shared_runners_minutes_limit` attribute ([#1232](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1232))
- datasource/gitlab_group: Add `membership_lock` attribute ([#1232](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1232))
- datasource/gitlab_group: Add `shared_runners_minutes_limit` attribute ([#1232](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1232))

## 3.19.0 (2022-11-10)

This release was tested against GitLab 15.1, 15.2 and 15.3 for both CE and EE.

This is the first release from the [new project on GitLab](https://gitlab.com/gitlab-org/terraform-provider-gitlab).

FEATURES

- **New Resource:** `gitlab_service_emails_on_push` ([#1305](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1305))

IMPROVEMENTS:

- resource/gitlab_project: Add `suggestion_commit_message` attribute ([#1249](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1249))
- datasource/gitlab_project: Add `suggestion_commit_message` attribute ([#1249](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1249))
- datasource/gitlab_projects: Add `suggestion_commit_message` attribute ([#1249](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1249))
- resource/gitlab_branch_protection: Support `no one` in `unprotect_access_level` ([#1278](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1278))

BUG FIXES:

- resource/gitlab_repository_file: Fix check if file exists during read ([#1260](https://gitlab.com/gitlab-org/terraform-provider-gitlab/-/merge_requests/1260))

## 3.18.0 (2022-09-05)

This release was tested against GitLab 15.1, 15.2 and 15.3 for both CE and EE.

FEATURES:

- **New Resource:** `gitlab_group_saml_link` ([#1243](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1243))

## 3.17.0 (2022-08-24)

This release was tested against GitLab 15.1, 15.2 and 15.3 for both CE and EE.

FEATURES:

- **New Data Source:** `gitlab_project_hook` ([#1204](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1204))
- **New Data Source:** `gitlab_project_hooks` ([#1204](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1204))
- **New Data Source:** `gitlab_project_membership` ([#593](https://github.com/gitlabhq/terraform-provider-gitlab/pull/593))
- **New Data Source:** `gitlab_repository_tree` ([#1198](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1198))
- **New Data Source:** `gitlab_group_hook` ([#1221](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1221))
- **New Data Source:** `gitlab_group_hooks` ([#1221](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1221))
- **New Resource:** `gitlab_group_hook` ([#1221](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1221))
- **New Resource:** `gitlab_application_settings` (experimental) ([#1201](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1201))
- **New Resource:** `gitlab_project_issue_board` ([#1173](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1173))
- **New Resource:** `gitlab_user_gpgkey` ([#1181](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1181))

IMPROVEMENTS:

- resource/gitlab_service_jira: Support `jira_issue_transition_id` attribute for GitLab 15.2 ([#1188](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1188))
- resource/gitlab_project_protected_environment: Add docs that users and groups must be shared with the project ([#1210](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1210))
- resource/gitlab_branch_protection: Automatically take ownership of projects default branch without an import ([#1216](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1216))
- resource/gitlab_group_ldap_link: Clarify value for `ldap_provider` attribute ([#1220](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1220))
- resource/gitlab_group_membership: Support `skip_subresources_on_destroy` and `unassign_issuables_on_destroy` removal option attributes ([#1209](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1209))
- resource/gitlab_project: Reference doc for required `gitlab_group_project_template` resource when using `template_project_id` attribute ([#1223](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1223))

BUG FIXES:

- resource/gitlab_user_sshkey: Ignore leading and trailing whitespaces in key ([#1175](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1175))
- resource/gitlab_project: Fix setting `ci_forward_deployment_enabled` to `false` during creation ([#1218](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1218))

## 3.16.1 (2022-07-11)

This release was tested against GitLab 14.10, 15.0 and 15.1 for both CE and EE.

BUG FIXES:

- resource/gitlab_project: Fix admin token requirement to check default branch protection ([#1169](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1169))

## 3.16.0 (2022-07-07)

This release was tested against GitLab 14.10, 15.0 and 15.1 for both CE and EE.

FEATURES:

- **New Data Source:** `gitlab_current_user` ([#1118](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1118))
- **New Data Source:** `gitlab_release_link` ([#1131](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1131))
- **New Data Source:** `gitlab_release_links` ([#1131](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1131))
- **New Resource:** `gitlab_release_link` ([#1131](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1131))
- **New Resource:** `gitlab_cluster_agent_token` ([#1147](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1147))

IMPROVEMENTS:

- resource/gitlab_project_protected_environment: Add `required_approval_count` attribute ([#1097](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1097))
- resource/gitlab_project_access_token: Add `owner` as possible value to `access_level` ([#1145](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1145))
- resource/gitlab_project_membership: Add `owner` as possible value to `access_level` ([#1145](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1145))
- resource/gitlab_project_share_group: Add `owner` as possible value to `access_level` ([#1145](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1145))
- resource/gitlab_project: Add `ci_default_git_depth` attribute ([#1146](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1146))
- datasource/gitlab_project: Add `ci_default_git_depth` attribute ([#1146](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1146))
- datasource/gitlab_projects: Add `ci_default_git_depth` attribute ([#1146](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1146))

BUG FIXES:

- resource/gitlab_project: Fix project creation when default branch protection is disabled on instance-level ([#1128](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1128))
- resource/gitlab_project: Fix a case where a change to a project in terraform can never apply when certain fields are modified ([#1158](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1158))
- resource/gitlab_project: Fix passing `false` to API for explicitly set optional attributes ([#1152](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1152))
- resource/gitlab_group: Fix passing false to API for explicitly set optional attributes ([#1152](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1152))

## 3.15.1 (2022-06-08)

This release was tested against GitLab 14.9, 14.10 and 15.0 for both CE and EE.

BUG FIXES:

- resource/gitlab_service_microsoft_teams: Fix removal from state when integration is not found ([#1113](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1113))

## 3.15.0 (2022-05-29)

This release was tested against GitLab 14.9, 14.10 and 15.0 for both CE and EE.

FEATURES:

- **New Data Source:** `gitlab_cluster_agent` ([#1073](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1073))
- **New Data Source:** `gitlab_cluster_agents` ([#1073](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1073))
- **New Data Source:** `gitlab_project_milestone` ([#1044](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1044))
- **New Data Source:** `gitlab_project_milestones` ([#1044](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1044))
- **New Resource:** `gitlab_project_milestone` ([#1044](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1044))
- **New Resource:** `gitlab_runner` ([#1049](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1049))
- **New Resource:** `gitlab_cluster_agent` ([#1073](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1073))

IMPROVEMENTS:

- resource/gitlab_group: Allow value `3` for `default_branch_protection` attribute ([#1070](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1070))
- resource/gitlab_project_badge: Add `name` attribute ([#1052](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1052))
- resource/gitlab_group: Transfer a subgroup does not longer re-create the group ([#1078](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1078))
- resource/gitlab_topic: Add `name` attribute ([#1095](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1095))

BUG FIXES:

- resource/gitlab_project_issue: Remove `Optional` from `Computed`-only attributes ([#1081](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1081))
- datasource/gitlab_project_issues: Fix type of `not_milestone` attribute from list of strings to a single string ([#1095](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1095))

## 3.14.0 (2022-05-02)

FEATURES:

- **New Data Source:** `gitlab_project_variable` ([#990](https://github.com/gitlabhq/terraform-provider-gitlab/pull/990))
- **New Data Source:** `gitlab_project_variables` ([#990](https://github.com/gitlabhq/terraform-provider-gitlab/pull/990))
- **New Data Source:** `gitlab_group_variable` ([#990](https://github.com/gitlabhq/terraform-provider-gitlab/pull/990))
- **New Data Source:** `gitlab_group_variables` ([#990](https://github.com/gitlabhq/terraform-provider-gitlab/pull/990))
- **New Data Source:** `gitlab_instance_variable` ([#990](https://github.com/gitlabhq/terraform-provider-gitlab/pull/990))
- **New Data Source:** `gitlab_instance_variables` ([#990](https://github.com/gitlabhq/terraform-provider-gitlab/pull/990))
- **New Resource:** `gitlab_group_project_file_template` ([#971](https://github.com/gitlabhq/terraform-provider-gitlab/pull/971))
- **New Resource:** `gitlab_service_external_wiki` ([#1003](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1003))
- **New Resource:** `gitlab_project_runner_enablement` ([#1016](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1016))
- **New Resource:** `gitlab_personal_access_token` ([#1007](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1007))

IMPROVEMENTS:

- resource/gitlab_deploy_key: Fully support `can_push` attribute ([#1009](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1009))
- resource/gitlab_deploy_key_enable: Fully support `can_push` attribute ([#1009](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1009))
- resource/gitlab_group_access_token: Support `owner` as access level ([#999](https://github.com/gitlabhq/terraform-provider-gitlab/pull/999))
- resource/gitlab_pipeline_trigger: Mark `token` attribute as sensitive ([#1034](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1034))
- resource/gitlab_project: Deprecate `build_coverage_regex` ([#1036](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1036))
- resource/gitlab_project_access_token: Add `access_level` attribute ([#997](https://github.com/gitlabhq/terraform-provider-gitlab/pull/997))
- resource/gitlab_project_protected_environment: Support multiple `deploy_access_levels` ([#1004](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1004))
- resource/gitlab_project_mirror: Support deletion on destroy ([#988](https://github.com/gitlabhq/terraform-provider-gitlab/pull/988))
- resource/gitlab_repository_file: Add `execute_filemode` attribute ([#1038](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1038))
- resource/gitlab_user: Add `namespace_id` attribute ([#987](https://github.com/gitlabhq/terraform-provider-gitlab/pull/987))
- datasource/gitlab_user: Add `namespace_id` attribute ([#987](https://github.com/gitlabhq/terraform-provider-gitlab/pull/987))
- datasource/gitlab_users: Add `namespace_id` attribute ([#987](https://github.com/gitlabhq/terraform-provider-gitlab/pull/987))

BUG FIXES:

- resource/gitlab_service_slack: Fix a resource ID bug that causes `gitlab_service_slack` resources that were created before provider version 3.9.0 to return an error. ([#1013](https://github.com/gitlabhq/terraform-provider-gitlab/pull/1013))

## 3.13.0 (2022-03-30)

NOTES:

- resource/gitlab_service_slack: There was a breaking change to this resource in version 3.9.0 which was fixed in 3.14.0. Thus, if you have `gitlab_service_slack` resources that were created before 3.9.0, you should skip this version.

FEATURES:

- **New Data Source:** `gitlab_instance_deploy_keys` ([#870](https://github.com/gitlabhq/terraform-provider-gitlab/pull/870))
- **New Data Source:** `gitlab_project_tags` ([#963](https://github.com/gitlabhq/terraform-provider-gitlab/pull/963))
- **New Data Source:** `gitlab_repository_file` ([#939](https://github.com/gitlabhq/terraform-provider-gitlab/pull/939))
- **New Resource**: `gitlab_project_environment` ([#938](https://github.com/gitlabhq/terraform-provider-gitlab/pull/938))
- **New Resource**: `gitlab_project_protected_environment` ([#938](https://github.com/gitlabhq/terraform-provider-gitlab/pull/938))
- **New Resource**: `gitlab_system_hook` ([#929](https://github.com/gitlabhq/terraform-provider-gitlab/pull/929))
- resource/gitlab_topic: Support deletion ([#967](https://github.com/gitlabhq/terraform-provider-gitlab/pull/967))
- resource/gitlab_topic: Support avatar images ([#968](https://github.com/gitlabhq/terraform-provider-gitlab/pull/968))
- resource/gitlab_repository_file: Support using plain text `content` to beautify plans ([#972](https://github.com/gitlabhq/terraform-provider-gitlab/pull/972))

IMPROVEMENTS:

- resource/gitlab_branch_protection: Make `push_access_level` and `merge_access_level` optional ([#934](https://github.com/gitlabhq/terraform-provider-gitlab/pull/934))
- resource/gitlab_branch_protection: Add `unprotect_access_level` and `allowed_to_unprotect` attributes ([#934](https://github.com/gitlabhq/terraform-provider-gitlab/pull/934))
- resource/gitlab_pipeline_schedule: Use single GET API to read resource details to increase performance ([#955](https://github.com/gitlabhq/terraform-provider-gitlab/pull/955))
- resource/gitlab_project_variable: Use single GET API to read resource details to increase performance ([#953](https://github.com/gitlabhq/terraform-provider-gitlab/pull/953))
- resource/gitlab_deploy_token: Support `terraform import` ([#960](https://github.com/gitlabhq/terraform-provider-gitlab/pull/960))
- resource/gitlab_project_access_token: Support `terraform import` ([#960](https://github.com/gitlabhq/terraform-provider-gitlab/pull/960))
- resource/gitlab_project_hook: Support `terraform import` ([#960](https://github.com/gitlabhq/terraform-provider-gitlab/pull/960))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `analytics_access_level` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `auto_cancel_pending_pipelines` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `auto_devops_deploy_strategy` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `auto_devops_enabled` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `autoclose_referenced_issues` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `build_git_strategy` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `builds_access_level` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `container_expiration_policy` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `container_registry_access_level` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `emails_disabled` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `external_authorization_classification_label` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `forking_access_level` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `issues_access_level` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `merge_commit_template` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `merge_requests_access_level` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `operations_access_level` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `public_builds` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `repository_access_level` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `repository_storage` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `requirements_access_level` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `resolve_outdated_diff_discussions` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `security_and_compliance_access_level` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `squash_commit_template` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `topics` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_project, datasource/gitlab_project, datasource/gitlab_projects: Add `wiki_access_level` attribute ([#917](https://github.com/gitlabhq/terraform-provider-gitlab/pull/917))
- resource/gitlab_managed_license: Add support for "allowed" and "denied" to align with upcoming GitLab 15.0 deprecations ([#952](https://github.com/gitlabhq/terraform-provider-gitlab/pull/952))

BUG FIXES:

- resource/gitlab_deploy_token: Implement pagination when reading tokens to find all existing tokens ([#941](https://github.com/gitlabhq/terraform-provider-gitlab/pull/941))
- resource/gitlab_project_approval_rule: Implement pagination when reading approval rules to find all existing ones ([#950](https://github.com/gitlabhq/terraform-provider-gitlab/pull/950))
- resource/gitlab_repository_file: Implement locking and retry within the provider to mitigate parallelism limits ([#964](https://github.com/gitlabhq/terraform-provider-gitlab/pull/964))

## 3.12.0 (2022-03-08)

NOTES:

- resource/gitlab_service_slack: There was a breaking change to this resource in version 3.9.0 which was fixed in 3.14.0. Thus, if you have `gitlab_service_slack` resources that were created before 3.9.0, you should skip this version.

FEATURES:

- **New Resource:** `gitlab_project_tag` ([#910](https://github.com/gitlabhq/terraform-provider-gitlab/pull/910))
- **New Resource:** `gitlab_project_issue` ([#891](https://github.com/gitlabhq/terraform-provider-gitlab/pull/891))
- **New Data Source:** `gitlab_project_tag` ([#910](https://github.com/gitlabhq/terraform-provider-gitlab/pull/910))
- **New Data Source:** `gitlab_project_issue` ([#891](https://github.com/gitlabhq/terraform-provider-gitlab/pull/891))
- **New Data Source:** `gitlab_project_issues` ([#891](https://github.com/gitlabhq/terraform-provider-gitlab/pull/891))

IMPROVEMENTS:

- datasource/gitlab_group: Add `prevent_forking_outside_group` attribute ([#914](https://github.com/gitlabhq/terraform-provider-gitlab/pull/914))
- resource/gitlab_group: Add `prevent_forking_outside_group` attribute ([#914](https://github.com/gitlabhq/terraform-provider-gitlab/pull/914))
- resource/gitlab_project_approval_rule: Add `rule_type` attribute ([#916](https://github.com/gitlabhq/terraform-provider-gitlab/pull/916))

BUG FIXES:

- resource/gitlab_project: Fix deletion drift handling ([#924](https://github.com/gitlabhq/terraform-provider-gitlab/pull/924))
- resource/gitlab_project_badge: Fix deletion drift handling ([#924](https://github.com/gitlabhq/terraform-provider-gitlab/pull/924))
- resource/gitlab_group_badge: Fix deletion drift handling ([#924](https://github.com/gitlabhq/terraform-provider-gitlab/pull/924))

## 3.11.1 (2022-03-02)

NOTES:

- resource/gitlab_service_slack: There was a breaking change to this resource in version 3.9.0 which was fixed in 3.14.0. Thus, if you have `gitlab_service_slack` resources that were created before 3.9.0, you should skip this version.

BUG FIXES:

- resource/gitlab_project: fix waiting for default branch protection during creation ([#908](https://github.com/gitlabhq/terraform-provider-gitlab/pull/908))

## 3.11.0 (2022-03-01)

NOTES:

- resource/gitlab_service_slack: There was a breaking change to this resource in version 3.9.0 which was fixed in 3.14.0. Thus, if you have `gitlab_service_slack` resources that were created before 3.9.0, you should skip this version.

FEATURES:

- **New Resource:** `resource/gitlab_user_sshkey` ([#903](https://github.com/gitlabhq/terraform-provider-gitlab/pull/903))

IMPROVEMENTS:

- resource/gitlab_instance_variable: better error message for invalid masked variable values ([#895](https://github.com/gitlabhq/terraform-provider-gitlab/pull/895))
- resource/gitlab_group_variable: better error message for invalid masked variable values ([#895](https://github.com/gitlabhq/terraform-provider-gitlab/pull/895))
- resource/gitlab_project: Add `merge_pipelines_enabled` and `merge_trains_enabled` attributes ([#900](https://github.com/gitlabhq/terraform-provider-gitlab/pull/900))
- resource/gitlab_project_level_mr_approvals: Add `required_password_to_approve` attribute ([#808](https://github.com/gitlabhq/terraform-provider-gitlab/pull/808))
- resource/gitlab_user: Add support for `deactivated` user state ([#899](https://github.com/gitlabhq/terraform-provider-gitlab/pull/899))

BUG FIXES:

- resource/gitlab_branch_protection: fix issue claiming that no valid access level([#892](https://github.com/gitlabhq/terraform-provider-gitlab/pull/892))

## 3.10.1 (2022-02-24)

NOTES:

- resource/gitlab_service_slack: There was a breaking change to this resource in version 3.9.0 which was fixed in 3.14.0. Thus, if you have `gitlab_service_slack` resources that were created before 3.9.0, you should skip this version.

BUG FIXES:

- resource/gitlab_branch_protection: Fix issue which claimed that `no valid access level` can be found ([#892](https://github.com/gitlabhq/terraform-provider-gitlab/pull/892))

## 3.10.0 (2022-02-23)

NOTES:

- resource/gitlab_service_slack: There was a breaking change to this resource in version 3.9.0 which was fixed in 3.14.0. Thus, if you have `gitlab_service_slack` resources that were created before 3.9.0, you should skip this version.

FEATURES:

- **New Resource:** `gitlab_group_access_token` ([#860](https://github.com/gitlabhq/terraform-provider-gitlab/pull/860))
- **New Resource:** `gitlab_topic` ([#871](https://github.com/gitlabhq/terraform-provider-gitlab/pull/871))

IMPROVEMENTS:

- datasource/gitlab_project: Add `printing_merge_request_link_enabled` attribute ([#783](https://github.com/gitlabhq/terraform-provider-gitlab/pull/783))
- datasource/gitlab_project: Add `ci_forward_deployment_enabled` attribute ([#732](https://github.com/gitlabhq/terraform-provider-gitlab/pull/732))
- datasource/gitlab_projects: Add `ci_forward_deployment_enabled` attribute ([#732](https://github.com/gitlabhq/terraform-provider-gitlab/pull/732))
- datasource/gitlab_group_membership: Support pagination ([#858](https://github.com/gitlabhq/terraform-provider-gitlab/pull/858))
- resource/gitlab_group_ldap_link: Add import support ([#771](https://github.com/gitlabhq/terraform-provider-gitlab/pull/771))
- resource/gitlab_project: Add `ci_forward_deployment_enabled` attribute ([#732](https://github.com/gitlabhq/terraform-provider-gitlab/pull/732))
- resource/gitlab_project: Add `printing_merge_request_link_enabled` attribute ([#783](https://github.com/gitlabhq/terraform-provider-gitlab/pull/783))
- resource/gitlab_project_hook: Add `releases_events` attribute ([#773](https://github.com/gitlabhq/terraform-provider-gitlab/pull/773))
- resource/gitlab_branch_protection: Add `allow_force_push` attribute ([#877](https://github.com/gitlabhq/terraform-provider-gitlab/pull/877))
- resource/gitlab_service_jira: Add `api_url` attribute ([#597](https://github.com/gitlabhq/terraform-provider-gitlab/pull/597))
- resource/gitlab_user: Add `state` attribute to allow blocking users ([#762](https://github.com/gitlabhq/terraform-provider-gitlab/pull/762))

BUG FIXES:

- datasource/gitlab_projects: Allow to get archived and unarchived repositories ([#855](https://github.com/gitlabhq/terraform-provider-gitlab/pull/855))
- resource/gitlab_group: Support setting `default_branch_protection` to `0` ([#856](https://github.com/gitlabhq/terraform-provider-gitlab/pull/856))
- resource/gitlab_group_ldap_link: Fix panic when setting group access level ([#873](https://github.com/gitlabhq/terraform-provider-gitlab/pull/873))
- resource/gitlab_project: Correctly handle push rules add and edit ([#838](https://github.com/gitlabhq/terraform-provider-gitlab/pull/838))
- resource/gitlab_project: Support creating project in group without default branch protection ([#856](https://github.com/gitlabhq/terraform-provider-gitlab/pull/856))
- resource/gitlab_project: Fix backwards-compatibility with 14.1 regarding the `squash_option` ([#867](https://github.com/gitlabhq/terraform-provider-gitlab/pull/867))
- resource/gitlab_project: Re-compute `path_with_namespace`, `ssh_url_to_repo`, `http_url_to_repo` and `web_url` attributes if `path` changes ([#875](https://github.com/gitlabhq/terraform-provider-gitlab/pull/875))

## 3.9.1 (2022-02-06)

NOTES:

- resource/gitlab_service_slack: There was a breaking change to this resource in version 3.9.0 which was fixed in 3.14.0. Thus, if you have `gitlab_service_slack` resources that were created before 3.9.0, you should skip this version.

BUGFIXES:

- Fix crash in `gitlab_user` data source

## 3.9.0 (2022-02-04)

NOTES:

- resource/gitlab_service_slack: There was a breaking change to this resource in version 3.9.0 which was fixed in 3.14.0. Thus, if you have `gitlab_service_slack` resources that were created before 3.9.0, you should skip this version.

FEATURES:

- 0519c96 - Add `gitlab_repository_file` resource (#724)
- a915ccb - Add the `gitlab_project_access_token` resource (#588)
- 8564a07 - Add `gitlab_group_custom_attribute`, `gitlab_project_custom_attribute`, and `gitlab_user_custom_attribute` (#731)
- 39b0b6d - Add support for `gitlab_group_badge` resource (#673)
- dd0da2b - Implement configuration of the integration "Microsoft Teams" (#308) (#784)
- febe745 - Add `gitlab_project_protected_branch` and `gitlab_project_protected_branches` data sources (#551)
- b4d4f8d - Support `early_auth_check` flag in provider config (#787)
- 1455db0 - Add `gitlab_managed_license` resource (#700)
- be59cd1 - New `archive_on_destroy` attribute for `gitlab_project` (#816)

ENHANCEMENTS:

- 9863a61 - Add missing attributes to documentation (#802)
- 84d729e - Improve documentation around authentication with GitLab (#803)
- a9edc4a - Add environment scope to `gitlab_group_variable` (#717)
- c5a2f34 - Support `issues_template` and `merge_requests_template` attributes in project resource (#796)
- 65b8e9c - Add minimal access level permissions (#747)
- 12ae791 - Added missing scopes to deploy token (#769)
- 1455db0 - Update allowed access levels in `gitlab_branch_protection`, `gitlab_group_ldap_link`, `gitlab_group_membership`, `gitlab_group_share_group`, `gitlab_project_membership`, `gitlab_project_share_group`, and `gitlab_tag_protection` (#819)
- 1455db0 - New attribute `group_access` in `gitlab_project_share_group` and `gitlab_group_ldap_link` (attribute `access_level` is now considered deprecated on those resources) (#819)

BUGFIXES:

- f3b0f31 - Handle manually removed resources (#318)
- fc84cc3 - Properly allow arguments `id`or `path_with_namespace` for project data source (#806)
- d7059cf - Do not recreate project mirror on every run (#632)
- e57bf1d - Fix branch_protection documentation (#780)
- 912b647 - Fix docs for `gitlab_project_level_mr_approvals` import (#766)
- e89922e - instance_cluster/group_cluster: Suppress whitespace diff for kubernetes_ca_cert (#728)
- edda219 - gitlab_user: Do not set skip_confirmation on read (#491)

## 3.8.0 (Nov 19, 2021)

ENHANCEMENTS:

- More examples and better documentation ([#654](https://github.com/gitlabhq/terraform-provider-gitlab/pull/654))
- Adding a first complete example code ([#670](https://github.com/gitlabhq/terraform-provider-gitlab/pull/670))
- Support running the provider using an OAuth token ([#686](https://github.com/gitlabhq/terraform-provider-gitlab/pull/686))
- Allow merge on skipped pipeline ([#705](https://github.com/gitlabhq/terraform-provider-gitlab/pull/705))
- support default_branch_protection on group ([#706](https://github.com/gitlabhq/terraform-provider-gitlab/pull/706))
- Bump gitlab.com/gitlab-org/api/client-go from 0.50.0 to 0.51.1 ([#718](https://github.com/gitlabhq/terraform-provider-gitlab/pull/718))
- Add squash option ([#719](https://github.com/gitlabhq/terraform-provider-gitlab/pull/719))

BUGFIXES:

- Suppress whitespace diffs for kubernetes_ca_cert attribute ([#665](https://github.com/gitlabhq/terraform-provider-gitlab/pull/665))
- Fix GitLab project membership example ([#684](https://github.com/gitlabhq/terraform-provider-gitlab/pull/684))
- Improve tests for initializing a project without README ([#730](https://github.com/gitlabhq/terraform-provider-gitlab/pull/730))

## 3.7.0 (July 20, 2021)

FEATURES:

- Add protected_branch_ids to gitlab_project_approval_rule ([#542](https://github.com/gitlabhq/terraform-provider-gitlab/pull/542))
- Add most Premium features for gitlab_branch_protection ([#556](https://github.com/gitlabhq/terraform-provider-gitlab/pull/556))
- Adds support for gitlab project badges ([#648](https://github.com/gitlabhq/terraform-provider-gitlab/pull/648))

ENHANCEMENTS:

- Add CustomCIPath to resource gitlab_project ([#662](https://github.com/gitlabhq/terraform-provider-gitlab/pull/662))
- add build coverage regex ([#627](https://github.com/gitlabhq/terraform-provider-gitlab/pull/627))
- Add tfproviderlint linter to CI ([#653](https://github.com/gitlabhq/terraform-provider-gitlab/pull/653))
- Documentation improvements ([#642](https://github.com/gitlabhq/terraform-provider-gitlab/pull/642))
- chore: add error handling to resourceGitlabProjectSetToState ([#649](https://github.com/gitlabhq/terraform-provider-gitlab/pull/649))
- Missing documentation for gitlab_instance_variable ([#602](https://github.com/gitlabhq/terraform-provider-gitlab/pull/602))
- Add support for importing Pipeline Schedules and Triggers ([#618](https://github.com/gitlabhq/terraform-provider-gitlab/pull/618))
- update reference to master branch to main ([#612](https://github.com/gitlabhq/terraform-provider-gitlab/pull/612))

BUGFIXES:

- Fix project approval rule tests ([#660](https://github.com/gitlabhq/terraform-provider-gitlab/pull/660))
- Fix markdown linter errors in branch_protection.md ([#656](https://github.com/gitlabhq/terraform-provider-gitlab/pull/656))
- fix: update default branch name to "main" ([#643](https://github.com/gitlabhq/terraform-provider-gitlab/pull/643))
- gitlab_project: Wait for template projects to be cloned/imported ([#621](https://github.com/gitlabhq/terraform-provider-gitlab/pull/621))

## 3.6.0 (Apr 6, 2021)

ENHANCEMENTS:

- Support the Note field in the User resource/data ([#572](https://github.com/gitlabhq/terraform-provider-gitlab/pull/572))
- add diffSuppressFunc for 'expires_at' attribute in 'deploy_token' ([#575](https://github.com/gitlabhq/terraform-provider-gitlab/pull/575))
- Update to Go 1.16 and terraform-plugin-sdk 1.16 ([#579](https://github.com/gitlabhq/terraform-provider-gitlab/pull/579))
- Bump gitlab.com/gitlab-org/api/client-go from 0.44.0 to 0.46.0 ([#586](https://github.com/gitlabhq/terraform-provider-gitlab/pull/586))

BUG FIXES:

- Fix "Run failed" on forks ([#565](https://github.com/gitlabhq/terraform-provider-gitlab/pull/565))

## 3.5.0 (Feb 18, 2021)

FEATURES:

- Add resource for project freeze periods ([#516](https://github.com/gitlabhq/terraform-provider-gitlab/pull/516))

ENHANCEMENTS:

- Update go version and go-gitlab version ([#523](https://github.com/gitlabhq/terraform-provider-gitlab/pull/523))
- Support additional attributes in `gitlab_project_hook` ([#525](https://github.com/gitlabhq/terraform-provider-gitlab/pull/525))
- Link badges in README to proper workflows ([#527](https://github.com/gitlabhq/terraform-provider-gitlab/pull/527))
- gitlab_project: Check each push rule individually ([#531](https://github.com/gitlabhq/terraform-provider-gitlab/pull/531))
- Allow `full_path` in addition to `id` in gitlab_project data source ([#532](https://github.com/gitlabhq/terraform-provider-gitlab/pull/532))
- Update test fixtures for better usability ([#535](https://github.com/gitlabhq/terraform-provider-gitlab/pull/535))
- Check for state change on user delete ([#539](https://github.com/gitlabhq/terraform-provider-gitlab/pull/539))
- Increase gitlab_project import timeout ([#536](https://github.com/gitlabhq/terraform-provider-gitlab/pull/536))
- Add optional mirror options ([#554](https://github.com/gitlabhq/terraform-provider-gitlab/pull/554))
- Remove vendor folder ([#546](https://github.com/gitlabhq/terraform-provider-gitlab/pull/546))
- Add dependabot config ([#558](https://github.com/gitlabhq/terraform-provider-gitlab/pull/558))
- Fix EE tests actually running against CE ([#564](https://github.com/gitlabhq/terraform-provider-gitlab/pull/564))
- Fix EE test mounting license as a directory ([#568](https://github.com/gitlabhq/terraform-provider-gitlab/pull/568))

BUG FIXES:

- fix deploy_token expiration ([#510](https://github.com/gitlabhq/terraform-provider-gitlab/pull/510))
- Fix group_share_group nil pointer reference ([#555](https://github.com/gitlabhq/terraform-provider-gitlab/pull/555))

## 3.4.0 (Jan 14, 2021)

FEATURES:

- Support sharing a group with another group ([#511](https://github.com/gitlabhq/terraform-provider-gitlab/pull/511))
- Support Project Mirroring ([#512](https://github.com/gitlabhq/terraform-provider-gitlab/pull/512))

## 3.3.0 (Nov 30, 2020)

FEATURES:

- Support instance level CI variables ([#389](https://github.com/gitlabhq/terraform-provider-gitlab/pull/389))

ENHANCEMENTS

- Add the pages_access_level parameter ([#472](https://github.com/gitlabhq/terraform-provider-gitlab/pull/472))
- Do not fail when project member does not exist ([#473](https://github.com/gitlabhq/terraform-provider-gitlab/pull/473))
- Make the runners_token on the project secret ([#474](https://github.com/gitlabhq/terraform-provider-gitlab/pull/474))
- Fix nil pointer dereference importing gitlab_user ([#490](https://github.com/gitlabhq/terraform-provider-gitlab/pull/490))
- Fix unit and acceptance tests not running ([#495](https://github.com/gitlabhq/terraform-provider-gitlab/pull/495))

## 3.2.0 (Nov 20, 2020)

FEATURES:

- Project Approval Rules ([#250](https://github.com/gitlabhq/terraform-provider-gitlab/pull/https://github.com/gitlabhq/terraform-provider-gitlab/pull/250))

ENHANCEMENTS

- Documentation for expires_at ([#482](https://github.com/gitlabhq/terraform-provider-gitlab/pull/482))
- Update set-env github action command ([484](https://github.com/gitlabhq/terraform-provider-gitlab/pull/484))

## 3.1.0 (Oct 16, 2020)

ENHANCEMENTS:

- Enable custom UserAgent ([#451](https://github.com/gitlabhq/terraform-provider-gitlab/pull/451))
- gitlab_project_mirror: Mark URL as sensitive ([#458](https://github.com/gitlabhq/terraform-provider-gitlab/pull/458))
- Remove old-style variable interpolation ([#456](https://github.com/gitlabhq/terraform-provider-gitlab/pull/456))

BUG FIXES:

- add pagination for ListPipelineSchedules ([#454](https://github.com/gitlabhq/terraform-provider-gitlab/pull/454))

## 3.0.0 (Sept 23, 2020)

BREAKING CHANGES:

- Resource `gitlab_project_push_rules` has been removed. You now instead specify project push rules using the `push_rules` attribute on the `gitlab_project` resource.
- The `shared_with_groups` attribute has been removed from the `gitlab_project` resource (but not the data source). You may use the `gitlab_project_share_group` resource instead.

NOTES:

- If you are using the `environment_scope` attribute of `gitlab_project_variable` to manage multiple variables with the same key, it is recommended to use GitLab 13.4+. See [this related GitLab issue](https://gitlab.com/gitlab-org/gitlab/-/issues/9912) for older versions.
- The ID format of the `gitlab_project_variable` resource changed. The upgrade should be automatic.
- The default value of the `gitlab_project_variable` resource's `environment_scope` attribute has changed from `0` to `*`.

FEATURES:

- **New Data Source:** `gitlab_group_membership` ([#264](https://github.com/gitlabhq/terraform-provider-gitlab/issues/264))
- **New Resource:** `gitlab_instance_cluster` ([#367](https://github.com/gitlabhq/terraform-provider-gitlab/issues/367))
- **New Resource:** `gitlab_project_level_mr_approvals` ([#356](https://github.com/gitlabhq/terraform-provider-gitlab/issues/356))
- **New Resource:** `gitlab_project_mirror` ([#358](https://github.com/gitlabhq/terraform-provider-gitlab/issues/358))
- **New Resource:** `gitlab_service_pipelines_email` ([#375](https://github.com/gitlabhq/terraform-provider-gitlab/issues/375))

ENHANCEMENTS:

- data-source/gitlab_project: New attributes `packages_enabled`, `path_with_namespace` and `push_rules` ([#405](https://github.com/gitlabhq/terraform-provider-gitlab/issues/405), [#403](https://github.com/gitlabhq/terraform-provider-gitlab/issues/403), [#422](https://github.com/gitlabhq/terraform-provider-gitlab/issues/422))
- resource/gitlab_branch_protection: New `code_owner_approval_required` attribute ([#380](https://github.com/gitlabhq/terraform-provider-gitlab/issues/380))
- resource/gitlab_project: New attributes `packages_enabled`, `path_with_namespace`, and `push_rules` ([#405](https://github.com/gitlabhq/terraform-provider-gitlab/issues/405), [#403](https://github.com/gitlabhq/terraform-provider-gitlab/issues/403), [#422](https://github.com/gitlabhq/terraform-provider-gitlab/issues/422))
- resource/gitlab_group: New attributes `share_with_group_lock`, `project_creation_level`, `auto_devops_enabled`, `emails_disabled`, `mentions_disabled`, `subgroup_creation_level`, `require_two_factor_authentication`, and `two_factor_grace_period` ([#362](https://github.com/gitlabhq/terraform-provider-gitlab/issues/362))
- resource/gitlab_group: Automatically detect removal ([#267](https://github.com/gitlabhq/terraform-provider-gitlab/issues/267))
- resource/gitlab_group_label: Can now be imported ([#339](https://github.com/gitlabhq/terraform-provider-gitlab/issues/339))
- resource/gitlab_project: New `import_url` attribute ([#381](https://github.com/gitlabhq/terraform-provider-gitlab/issues/381))
- resource/gitlab_project_push_rules: Can now be imported ([#360](https://github.com/gitlabhq/terraform-provider-gitlab/issues/360))
- resource/gitlab_project_variable: Better error message when a masked variable fails validation ([#371](https://github.com/gitlabhq/terraform-provider-gitlab/issues/371))
- resource/gitlab_project_variable: Automatically detect removal ([#409](https://github.com/gitlabhq/terraform-provider-gitlab/issues/409))
- resource/gitlab_service_jira: Automatically detect removal ([#337](https://github.com/gitlabhq/terraform-provider-gitlab/issues/337))
- resource/gitlab_user: The `email` attribute can be changed without forcing recreation ([#261](https://github.com/gitlabhq/terraform-provider-gitlab/issues/261))
- resource/gitlab_user: Require either the `password` or `reset_password` attribute to be set ([#262](https://github.com/gitlabhq/terraform-provider-gitlab/issues/262))

BUG FIXES:

- resource/gitlab_pipeline_schedule: Fix a rare error during deletion ([#364](https://github.com/gitlabhq/terraform-provider-gitlab/issues/364))
- resource/gitlab_pipeline_schedule_variable: Fix a rare error during deletion ([#364](https://github.com/gitlabhq/terraform-provider-gitlab/issues/364))
- resource/gitlab_project: Fix the `default_branch` attribute changing to `null` after first apply ([#343](https://github.com/gitlabhq/terraform-provider-gitlab/issues/343))
- resource/gitlab_project_share_group: Fix the `access_level` attribute not updating ([#421](https://github.com/gitlabhq/terraform-provider-gitlab/issues/421))
- resource/gitlab_project_share_group: Fix the share not working if the project is also managed ([#421](https://github.com/gitlabhq/terraform-provider-gitlab/issues/421))
- resource/gitlab_project_variable: Fix inconsistent reads for variables with non-unique keys ([#409](https://github.com/gitlabhq/terraform-provider-gitlab/issues/409))
- resource/gitlab_project_variable: Change the default `environment_scope` from `0` to `*` ([#409](https://github.com/gitlabhq/terraform-provider-gitlab/issues/409))
- resource/gitlab_service_jira: Fix a rare state inconsistency problem during creation ([#363](https://github.com/gitlabhq/terraform-provider-gitlab/issues/363))
- resource/gitlab_user: Fix some attributes saving incorrectly in state ([#261](https://github.com/gitlabhq/terraform-provider-gitlab/issues/261))

## 2.11.0 (July 24, 2020)

ENHANCEMENTS:

- Improvements to resource `gitlab_user` import
  ([#340](https://github.com/gitlabhq/terraform-provider-gitlab/issues/340))

## 2.10.0 (June 09, 2020)

FEATURES:

- **New Resource:** `gitlab_service_github`
  ([#311](https://github.com/gitlabhq/terraform-provider-gitlab/issues/311))

ENHANCEMENTS:

- add attribute `remove_source_branch_after_merge` to projects
  ([#289](https://github.com/gitlabhq/terraform-provider-gitlab/issues/289))

BUGFIXES:

- fix for flaky `gitlab_group` tests
  ([#320](https://github.com/gitlabhq/terraform-provider-gitlab/issues/320))
- Creating custom skip function for group_ldap_link tests.
  ([#328](https://github.com/gitlabhq/terraform-provider-gitlab/issues/328))

## 2.9.0 (June 01, 2020)

FEATURES:

- **New DataSource:** `gitlab_projects`
  ([#279](https://github.com/gitlabhq/terraform-provider-gitlab/issues/279))
- **New Resource:** `gitlab_deploy_token`
  ([#284](https://github.com/gitlabhq/terraform-provider-gitlab/issues/284))

ENHANCEMENTS:

- Add `management_project_id` for Group and Project Clusters
  ([#301](https://github.com/gitlabhq/terraform-provider-gitlab/issues/301))

## 2.8.0 (May 28, 2020)

FEATURES:

- **New Resource:** `gitlab_group_ldap_link`
  ([#296](https://github.com/gitlabhq/terraform-provider-gitlab/issues/296),
  [#316](https://github.com/gitlabhq/terraform-provider-gitlab/issues/316))

ENHANCEMENTS:

- Update resource gitlab_group_label to read labels from all pages
  ([#302](https://github.com/gitlabhq/terraform-provider-gitlab/issues/302))
- Provide a way to specify client cert and key
  ([#315](https://github.com/gitlabhq/terraform-provider-gitlab/issues/315))

BUGFIXES:

- Increase MaxIdleConnsPerHost in http.Transport
  ([#305](https://github.com/gitlabhq/terraform-provider-gitlab/issues/305))

## 2.7.0 (May 20, 2020)

- Implement `masked` parameters for `gitlab_group_variable`
  ([#271](https://github.com/gitlabhq/terraform-provider-gitlab/issues/271))

## 2.6.0 (April 08, 2020)

ENHANCEMENTS:

- Add jira flags
  ([#274](https://github.com/gitlabhq/terraform-provider-gitlab/issues/274))

## 2.5.1 (April 06, 2020)

BUGFIXES:

- Support for soft-delete of groups and projects in Gitlab Enterprise Edition
  ([#282](https://github.com/gitlabhq/terraform-provider-gitlab/issues/282),
  [#283](https://github.com/gitlabhq/terraform-provider-gitlab/issues/283),
  [#285](https://github.com/gitlabhq/terraform-provider-gitlab/issues/285),
  [#291](https://github.com/gitlabhq/terraform-provider-gitlab/issues/291))

ENHANCEMENTS:

- Switched from Travis CI to Github Actions
  ([#216](https://github.com/gitlabhq/terraform-provider-gitlab/issues/216))

## 2.5.0 (December 05, 2019)

ENHANCEMENTS:

- Implement `lfs_enabled`, `request_access_enabled`, and `pipelines_enabled` parameters for `gitlab_project`
  ([#225](https://github.com/gitlabhq/terraform-provider-gitlab/pull/225),
  [#226](https://github.com/gitlabhq/terraform-provider-gitlab/pull/226),
  [#227](https://github.com/gitlabhq/terraform-provider-gitlab/pull/227))

BUGFIXES:

- Fix label support when there is more than 20 labels on a project
  ([#229](https://github.com/gitlabhq/terraform-provider-gitlab/pull/229))
- Enable `environment_scope` for `gitlab_project_variable` lookup
  ([#228](https://github.com/gitlabhq/terraform-provider-gitlab/pull/229))
- Fix users data source when there is more than 20 users returned
  ([#230](https://github.com/gitlabhq/terraform-provider-gitlab/pull/230))

## 2.4.0 (November 28, 2019)

FEATURES:

- **New Resource:** `gitlab_group_label` ([#186](https://github.com/gitlabhq/terraform-provider-gitlab/pull/186))
- **New Resource:** `gitlab_group_cluster`
  ([#178](https://github.com/gitlabhq/terraform-provider-gitlab/pull/178))
- **New Resource:** `gitlab_pipeline_schedule_variable`
  ([#204](https://github.com/gitlabhq/terraform-provider-gitlab/pull/204))

ENHANCEMENTS:

- Add `runners_token` to gitlab groups ([#218](https://github.com/gitlabhq/terraform-provider-gitlab/pull/218))
- Add `reset_password` to `gitlab_user` ([#127](https://github.com/gitlabhq/terraform-provider-gitlab/pull/127))
- Update `access_level` available values ([#220](https://github.com/gitlabhq/terraform-provider-gitlab/pull/220))
- Make read callbacks graceful for `gitlab_project_share_group`, `gitlab_branch_protection` and
  `gitlab_label` resources ([#223](https://github.com/gitlabhq/terraform-provider-gitlab/pull/223))

BUGFIXES:

- Fix state not being updated for `gitlab_branch_protection`
  ([#166](https://github.com/gitlabhq/terraform-provider-gitlab/pull/166))
- Set ForceNew for `gitlab_pipeline_schedule` `project`
  ([#203](https://github.com/gitlabhq/terraform-provider-gitlab/pull/203))

## 2.3.0 (October 17, 2019)

_We would like to thank Gitlab, which has provided us a EE license. This project
is now tested against Gitlab CE and Gitlab EE._

FEATURES:

- **New Resource:** `gitlab_project_push_rules` ([#163](https://github.com/gitlabhq/terraform-provider-gitlab/pull/163))
- **New Resource:** `gitlab_deploy_key_enable` ([#176](https://github.com/gitlabhq/terraform-provider-gitlab/pull/176))
- **New Resource:** `gitlab_project_share_group` ([#167](https://github.com/gitlabhq/terraform-provider-gitlab/pull/167))

ENHANCEMENTS:

- Add `initialize_with_readme` to `gitlab_project` ([#179](https://github.com/gitlabhq/terraform-provider-gitlab/issues/179))
- Add support for more variable options ([#169](https://github.com/gitlabhq/terraform-provider-gitlab/issues/169))
- Documentation improvements ([#168](https://github.com/gitlabhq/terraform-provider-gitlab/issues/168), [#187](https://github.com/gitlabhq/terraform-provider-gitlab/issues/187), [#171](https://github.com/gitlabhq/terraform-provider-gitlab/issues/171))

BUGFIXES:

- Fix tag protection URL
  ([#156](https://github.com/gitlabhq/terraform-provider-gitlab/issues/156))
- Properly manage the default branch in a git repo
  ([#158](https://github.com/gitlabhq/terraform-provider-gitlab/issues/158))
- Resolve triggers pagination issue by calling `GetPipelineTrigger`
  ([#173](https://github.com/gitlabhq/terraform-provider-gitlab/issues/173))

## 2.2.0 (June 12, 2019)

FEATURES:

- **New Resource:** `gitlab_service_jira` ([#101](https://github.com/gitlabhq/terraform-provider-gitlab/pull/101))
- **New Resource:** `gitlab_pipeline_schedule` ([#116](https://github.com/gitlabhq/terraform-provider-gitlab/pull/116))

ENHANCEMENTS:

- Add `archived` argument to `gitlab_project` ([#148](https://github.com/gitlabhq/terraform-provider-gitlab/issues/148))
- Add `managed` argument to `gitlab_project_cluster` ([#137](https://github.com/gitlabhq/terraform-provider-gitlab/issues/137))

## 2.1.0 (May 29, 2019)

FEATURES:

- **New Datasource**: `gitlab_group` ([#129](https://github.com/gitlabhq/terraform-provider-gitlab/issues/129))

## 2.0.0 (May 23, 2019)

This is the first release to support Terraform 0.12.

BACKWARDS INCOMPATIBILITIES:

- **all**: Previous versions of this provider silently removed state from state when
  Gitlab returned an error 404. Now we error on this and you must reconciliate
  the state (e.g. `terraform state rm`). We have done this because we can not
  make the difference between permission denied and resources removed outside of
  terraform (gitlab returns 404 in both cases)
  ([#130](https://github.com/gitlabhq/terraform-provider-gitlab/pull/130))

FEATURES:

- **New Resource:** `gitlab_tag_protection` ([#125](https://github.com/gitlabhq/terraform-provider-gitlab/pull/125))

ENHANCEMENTS:

- Add `container_registry_enabled` argument to `gitlab_project` ([#115](https://github.com/gitlabhq/terraform-provider-gitlab/issues/115))
- Add `shared_runners_enabled` argument to `gitlab_project` ([#134](https://github.com/gitlabhq/terraform-provider-gitlab/issues/134) [#104](https://github.com/gitlabhq/terraform-provider-gitlab/issues/104))

## 1.3.0 (May 03, 2019)

FEATURES:

- **New Resource:** `gitlab_service_slack` ([#96](https://github.com/gitlabhq/terraform-provider-gitlab/issues/96))
- **New Resource:** `gitlab_branch_protection` ([#68](https://github.com/gitlabhq/terraform-provider-gitlab/issues/68))

ENHANCEMENTS:

- Support for request/response logging when >`DEBUG` severity is set ([#93](https://github.com/gitlabhq/terraform-provider-gitlab/issues/93))
- Datasource `gitlab_user` supports user_id, email lookup and return lots of new attributes ([#102](https://github.com/gitlabhq/terraform-provider-gitlab/issues/102))
- Resource `gitlab_deploy_key` can now be imported ([#197](https://github.com/gitlabhq/terraform-provider-gitlab/issues/97))
- Add `tags` attribute for `gitlab_project` ([#106](https://github.com/gitlabhq/terraform-provider-gitlab/pull/106))

BUGFIXES:

- Documentation fixes ([#108](https://github.com/gitlabhq/terraform-provider-gitlab/issues/108), [#113](https://github.com/gitlabhq/terraform-provider-gitlab/issues/113))

## 1.2.0 (February 19, 2019)

FEATURES:

- **New Datasource:** `gitlab_users` ([#79](https://github.com/gitlabhq/terraform-provider-gitlab/issues/79))
- **New Resource:** `gitlab_pipeline_trigger` ([#82](https://github.com/gitlabhq/terraform-provider-gitlab/issues/82))
- **New Resource:** `gitlab_project_cluster` ([#87](https://github.com/gitlabhq/terraform-provider-gitlab/issues/87))

ENHANCEMENTS:

- Supports "No one" and "maintainer" permissions ([#83](https://github.com/gitlabhq/terraform-provider-gitlab/issues/83))
- `gitlab_project.shared_with_groups` is now order-independent ([#86](https://github.com/gitlabhq/terraform-provider-gitlab/issues/86))
- add `merge_method`, `only_allow_merge_if_*`, `approvals_before_merge` parameters to `gitlab_project` ([#72](https://github.com/gitlabhq/terraform-provider-gitlab/issues/72), [#88](https://github.com/gitlabhq/terraform-provider-gitlab/issues/88))

## 1.1.0 (January 14, 2019)

FEATURES:

- **New Resource:** `gitlab_project_membership`
- **New Resource:** `gitlab_group_membership` ([#8](https://github.com/gitlabhq/terraform-provider-gitlab/issues/8))
- **New Resource:** `gitlab_project_variable` ([#47](https://github.com/gitlabhq/terraform-provider-gitlab/issues/47))
- **New Resource:** `gitlab_group_variable` ([#47](https://github.com/gitlabhq/terraform-provider-gitlab/issues/47))

BACKWARDS INCOMPATIBILITIES:

`gitlab_project_membership` is not compatible with a previous _unreleased_ version due to an id change resource will need to be reimported manually
e.g

```bash
terraform state rm gitlab_project_membership.foo
terraform import gitlab_project_membership.foo 12345:1337
```

## 1.0.0 (October 06, 2017)

BACKWARDS INCOMPATIBILITIES:

- This provider now uses the v4 api. It means that if you set up a custom API url, you need to update it to use the /api/v4 url. As a side effect, we no longer support Gitlab < 9.0. ([#20](https://github.com/gitlabhq/terraform-provider-gitlab/issues/20))
- We now support Parent ID for `gitlab_groups`. However, due to a limitation in
  the gitlab API, changing a Parent ID requires destroying and recreating the
  group. Since previous versions of this provider did not support it, there are
  chances that terraform will try do delete all your nested group when you
  update to 1.0.0. A workaround to prevent this is to use the `ignore_changes`
  lifecycle parameter. ([#28](https://github.com/gitlabhq/terraform-provider-gitlab/issues/28))

```
resource "gitlab_group" "nested_group" {
  name = "bar-name-%d"
  path = "bar-path-%d"
  lifecycle {
    ignore_changes = ["parent_id"]
  }
}
```

FEATURES:

- **New Resource:** `gitlab_user` ([#23](https://github.com/gitlabhq/terraform-provider-gitlab/issues/23))
- **New Resource:** `gitlab_label` ([#22](https://github.com/gitlabhq/terraform-provider-gitlab/issues/22))

IMPROVEMENTS:

- Add `cacert_file` and `insecure` options to the provider. ([#5](https://github.com/gitlabhq/terraform-provider-gitlab/issues/5))
- Fix race conditions with `gitlab_project` deletion. ([#19](https://github.com/gitlabhq/terraform-provider-gitlab/issues/19))
- Add `parent_id` argument to `gitlab_group`. ([#28](https://github.com/gitlabhq/terraform-provider-gitlab/issues/28))
- Add support for `gitlab_project` import. ([#30](https://github.com/gitlabhq/terraform-provider-gitlab/issues/30))
- Add support for `gitlab_groups` import. ([#31](https://github.com/gitlabhq/terraform-provider-gitlab/issues/31))
- Add `path` argument for `gitlab_project`. ([#21](https://github.com/gitlabhq/terraform-provider-gitlab/issues/21))
- Fix indempotency issue with `gitlab_deploy_key` and white spaces. ([#34](https://github.com/gitlabhq/terraform-provider-gitlab/issues/34))

## 0.1.0 (June 20, 2017)

NOTES:

- Same functionality as that of Terraform 0.9.8. Repacked as part of [Provider Splitout](https://www.hashicorp.com/blog/upcoming-provider-changes-in-terraform-0-10/)
