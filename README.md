## get_github_app_token

### Description

Action for getting an access token from a GitHub application and adding (optionally) it to the .gitconfig.  This can be used instead of a PAT

### Inputs

| name | description | required | default |
| --- | --- | --- | --- |
| `add_token_to_gitconfig` | <p>Add token to .gitconfig file</p> | `false` | `true` |
| `application_id` | <p>GitHub application app ID</p> | `true` | `""` |
| `application_installation_org` | <p>Private Key from org secrets</p> | `false` | `etn-ccis` |
| `application_private_key` | <p>Private Key for the Github app usually sent from org secrets</p> | `true` | `""` |
| `skip_token_revoke` | <p>Skip revoking the token at the end of the workflow</p> | `false` | `true` |
| `token_timeout` | <p>Not ready for use yet</p> | `false` | `60` |


### Outputs

| name | description |
| --- | --- |
| `token` | <p>App Access Token to use</p> |


### Runs

This action is a `composite` action.

### Usage

```yaml
- uses: ***PROJECT***@***VERSION***
  with:
    add_token_to_gitconfig:
    # Add token to .gitconfig file
    #
    # Required: false
    # Default: true

    application_id:
    # GitHub application app ID
    #
    # Required: true
    # Default: ""

    application_installation_org:
    # Private Key from org secrets
    #
    # Required: false
    # Default: etn-ccis

    application_private_key:
    # Private Key for the Github app usually sent from org secrets
    #
    # Required: true
    # Default: ""

    skip_token_revoke:
    # Skip revoking the token at the end of the workflow
    #
    # Required: false
    # Default: true

    token_timeout:
    # Not ready for use yet
    #
    # Required: false
    # Default: 60
```