Differences:

### C#

1. Nswag generates all classes as partial, while OAC generates only client API container classes as partial. Reason: I would like the integrity of client models reflecting the service models published, so you won't mistakenly send a payload with extra properties which some services would hate; and for client API container, occasionally you may find a need to introduce a few more helper functions.
1. NSwag codes include directives of pragma to disable some CA rules, while OAC codes won't include such. Reason: It is a good practice to put the client API codes generated in a dedicated CSProj, and you simply don't apply CA to this project.