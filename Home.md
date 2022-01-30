Welcome to the chat-app wiki

This App is a demo application for using the best practices for secure Authentication, Authorization processes.
It covers secure communication between a given user on a client application and a given micro-service, and also secure communication between
a given micro-service to another micro-service.

In terms of security it provides protection against `XSS`, `CSRF\XSRF` attacks and uses the `JWT` to authorise and manage the given user session.

The client application is build using `React` and the all other micro-services are built using `Express` (Node.js).

The entire client and micro services are managed by a Docker using `docker-compose`.
