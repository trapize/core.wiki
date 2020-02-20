# Secrets Management
Secrets are difficult to manage. At best they are cumbersome and difficult to keep secure. At worse a developer checks in a secret into your repo and pushes it to the remote. Secret Management is here to help.

## Wait, there are no implementations...
Correct. The secrets management project simply provides the shape, or interface, that you should implement with your secret management strategy, so that the Trapize classes that require a secret manager have the shape of things to come.

## But how does this help solve the problem?
It doesn't, directly. It provides a few additional interfaces that are there to nudge you in the right direction. There are also plans to include a project that has an implementation that uses Google Key Management and Google Storage. This project will store an encrypted secret in a Google Storage bucket, and retrieve it when needed, then use Google KMS to decrypt the file, returning the secret to the application then removing the file from the local directory. 