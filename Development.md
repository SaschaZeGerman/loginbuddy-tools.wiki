# Development

**WIP!**

In this document you should find all details that are needed to get started with using Loginbuddy-Tools.

## How it's implemented

Loginbuddy-Tools is a java library that is meant to connect to a Loginbuddy Docker container from within your web application.

**NOTE: This is a *Spring* free implementation! If you are looking for a Spring project, please search somewhere else! Loginbuddy-Tools is handcrafted, for the good and the bad!**

## Getting started with Loginbuddy-Tools

To build Loginbuddy-Tools you need these tools:

- java jdk11
- maven

Add the following to your hosts file:

- **127.0.0.1 loginbuddy-sidecar**

## Building Loginbuddy-Tools

After verifying that required tools are available, run this command (without running tests):

- `mvn -DskipTests clean package`

If all went well you will find *client-sdk-1.0.0.jar* in *{loginbuddy-tools}/target*.

You can now add that jar file as a dependency into your java project and use it.

### Building Loginbuddy-Tools with tests

To test the code during the build it is necessary to run an instance of *loginbuddy-sidecar*.

## Using the client-sdk

- The simplest use case:
 
```
Within a java servlet:

...
SidecarClient authRequest = SidecarClient.createAuthRequest(provider).build();  // connects to loginbuddy-sidecar to request the authorizationUrl
response.sendRedirect(authRequest.getAuthorizationUrl());  // the servlet redirects the browser to authoriztionUrl
...

```