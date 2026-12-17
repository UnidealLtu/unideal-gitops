# UniDeal - Architecture Documentation

## 1. Architecture Overview

UniDeal is a web-based marketplace where users can browse, publish, and manage listings. Users can browse advertisements without authentication, while logged-in users can create listings, manage their advertisements, and save favorites.

The application uses a microservice-based architecture consisting of a React frontend, two FastAPI backend services, a Python background worker, RabbitMQ, and a shared PostgreSQL database.

The system runs on Kubernetes (K3s) and uses GitHub Actions, GHCR, Helm, and Argo CD for container builds and GitOps deployment.

The architecture is documented using the C4 model and D2 diagrams.

## 2. C1 - System Context Diagram

![UniDeal System Context](diagrams/context.svg)

The System Context Diagram shows how users interact with UniDeal and its authentication system.

Users access UniDeal through a web browser. Keycloak handles authentication using OpenID Connect.

## 3. C2 - Container Diagram

![UniDeal Container Diagram](diagrams/containers.svg)

The Container Diagram shows the application's main components and their communication.

| Component | Responsibility |
|---|---|
| React Frontend | Provides the user interface. |
| Listings Service | Manages advertisements through a FastAPI REST API. |
| Profile Service | Manages user favorites through a FastAPI REST API. |
| PostgreSQL | Stores listing and profile-related data in one shared database. |
| RabbitMQ | Handles asynchronous event communication. |
| Profile Worker | Processes listing deletion events and removes related favorites. |
| Keycloak | Provides user authentication. |

The frontend communicates with the backend services using REST APIs. Both backend services access PostgreSQL.

RabbitMQ enables asynchronous communication between the Listings Service and Profile Worker.

## 4. C3 - Component Diagram

![Listings Service Component Diagram](diagrams/components.svg)

The Component Diagram illustrates the logical responsibilities within the Listings Service.

These include handling HTTP requests, validating authentication and authorization, processing listing operations, accessing PostgreSQL, and publishing events to RabbitMQ.

The diagram represents a logical view of the service and should reflect the implemented source code.

## 5. Dynamic Diagram – Listing Deletion

![Listing Deletion Event Flow](diagrams/dynamic.svg)

The Dynamic Diagram illustrates the communication between services when a listing is deleted.

1. The user deletes a listing through the React frontend.
2. The Listings Service handles the request and deletes the listing from PostgreSQL.
3. A `listing.deleted` event is published to RabbitMQ.
4. RabbitMQ delivers the event to the Profile Worker.
5. The Profile Worker removes favorites associated with the deleted listing.

This demonstrates event-driven communication without requiring direct synchronous communication between the Listings Service and Profile Worker.

## 6. Kubernetes Deployment Diagram

![UniDeal Kubernetes Deployment](diagrams/deployment.svg)

The Deployment Diagram shows how UniDeal is deployed on an Ubuntu virtual machine running K3s.

The application uses separate Kubernetes namespaces:

| Namespace | Purpose |
|---|---|
| `unideal-dev` | Development environment |
| `unideal-prod` | Production environment |
| `argocd` | GitOps deployment management |

Both application environments contain the React frontend, backend services, Profile Worker, RabbitMQ, and PostgreSQL.

Traefik handles incoming HTTPS traffic, while Keycloak provides authentication.

GitHub Actions builds container images that are stored in GHCR. Argo CD uses Helm and GitOps configuration from GitHub to synchronize the application deployments with Kubernetes.

## 7. Architectural Decisions

UniDeal separates listing management and profile functionality into independently deployed backend services.

A shared PostgreSQL database was chosen to simplify infrastructure and database management, although this creates some coupling between the services.

RabbitMQ enables loosely coupled, asynchronous communication between the Listings Service and Profile Worker.

K3s provides container orchestration, while Helm and Argo CD support reproducible deployments through GitOps.

## 8. Architecture Diagrams

All architecture diagrams are created using D2 and maintained in the GitHub repository.

| Diagram | D2 Source |
|---|---|
| System Context (C1) | `diagrams/context.d2` |
| Container (C2) | `diagrams/containers.d2` |
| Component (C3) | `diagrams/components.d2` |
| Dynamic Diagram | `diagrams/dynamic.d2` |
| Deployment Diagram | `diagrams/deployment.d2` |

Each D2 source file has a corresponding SVG file used in this documentation.
