# RepoSyncUpdateParameters

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Display name for the repo sync. | [optional] 
**owner_id** | **str** | Code of the user to assign as owner. Requires &#x60;manage_github_sync?&#x60; permission on the project; returns &#x60;403&#x60; if not satisfied.  | [optional] 
**access_token** | **str** | Replaces the stored git provider access token. Only accepted for syncs that connect via a personal or self-hosted access token; returns &#x60;422&#x60; for syncs using other authentication methods. The new token must be able to access the same repository the sync is already configured for. When the request is authenticated via the &#x60;access_token&#x60; query or body parameter, this field is not applied and the stored token remains unchanged. Never returned in the response. This parameter is deprecated. Please use &#x60;git_access_token&#x60; instead.  | [optional] 
**git_access_token** | **str** | Git access token for the repository. Always used as the git credential, regardless of how the request is authenticated. When both &#x60;access_token&#x60; and &#x60;git_access_token&#x60; are supplied, &#x60;git_access_token&#x60; takes precedence. Submitting a blank value returns a 422 error. Never returned in the response.  | [optional] 
**export_triggers** | **List[str]** | Replaces the current set of automatic export triggers. Requires &#x60;manage_github_sync?&#x60; permission on the project and the automatic export feature to be enabled for the account. Accepted values: &#x60;schedule&#x60;, &#x60;branch_merged&#x60;, &#x60;job_completed&#x60;.  | [optional] 
**export_schedule** | [**RepoSyncUpdateParametersExportSchedule**](RepoSyncUpdateParametersExportSchedule.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


