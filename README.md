# 🎓 Mirai Academy (BR-EDU)


## 📖 Résumé exécutif

Mirai Academy, connue en interne sous le nom de code **BR-EDU**, est une plateforme EdTech hautement modulaire, scalable et entièrement intégrée, conçue pour répondre aux besoins de l’écosystème éducatif tunisien.

Elle permet de connecter les étudiants, les parents, les professeurs et l’administration à travers des portails spécialisés, une communication en temps réel et des fonctionnalités basées sur l’intelligence artificielle.

Développée avec **Spring Modulith** côté backend et **Angular 18** côté frontend, son architecture garantit une séparation claire des domaines métiers, de hautes performances et une sécurité de niveau entreprise.

## 🏗️ Architecture backend orientée Domain-Driven Design

Le backend est divisé en **18 contextes métiers délimités** grâce à Spring Modulith.
Cette organisation permet d’éviter l’entrelacement du code dans un monolithe classique et permet aux modules de communiquer de manière asynchrone via les événements Spring Application Events.

## 1. Gestion des identités et des accès

Modules : `user`, `shared`

Ce module met en place une architecture basée sur **Single Table Inheritance (STI)** afin de gérer le polymorphisme dynamique des utilisateurs.

### Entités principales

* `User` : classe abstraite de base
* `Student`
* `Professor`
* `Parent`
* `Admin`

### Sous-système de sécurité

* `RefreshToken`
* `PasswordResetToken`
* `EmailVerificationToken`
* `UserSession`
* `AdminAuditLog`
* `StudentCodeLockout`

### APIs

* `AuthController`
* `ProfileController`
* `AvailabilityController`

## 2. Moteur financier

Module : `financial`

Ce module représente un système financier complet basé sur une logique de comptabilité en partie double, avec gestion des équivalents en dinars tunisiens.

### Entités principales

* `Transaction`
* `LedgerEntry`
* `PlatformWallet`
* `ProfessorWallet`

### Commerce

* `PackagePurchase`
* `PaymentPack`
* `StudentPackageSubscription`
* `AiSubscription`

### Paiements, revenus et indicateurs

* `ProfessorPayout`
* `DailyRevenue`
* `PlatformSettings`

### APIs

* `WalletController`
* `PayoutController`
* `AdminFinanceController`
* `PublicPlatformRateController`

## 3. Planification et réservations

Modules : `scheduling`, `calendar`

Ce module assure une gestion avancée du calendrier, avec détection des conflits et prise en charge des séries récurrentes.

### Entités principales

* `Session`
* `SessionSeries`
* `Booking`
* `SessionInvitation`
* `RescheduleResponse`

### APIs

* `SessionController`
* `BookingController`
* `SessionSeriesController`

## 4. Intelligence artificielle

Module : `ai`

Ce module intègre nativement des modèles de langage pour l’assistance en temps réel et la correction automatique.

### Fonctionnalités

* Chat assisté par IA en streaming via SSE
* Extraction de texte depuis des documents avec Apache POI et PDFBox
* Évaluation et correction automatique

### APIs

* `AiAgentController`
* `AiChatController`
* `AiAssignmentController`
* `AiEvaluationController`
* `AiGradingController`

## 5. Curriculum et catalogue

Modules : `catalog`, `subjectlevel`, `content`

Ce module permet de gérer la taxonomie éducative ainsi que les offres de cours.

### Entités principales

* `Course`
* `Subject`
* `Level`
* `SubjectLevel`

### APIs

* `CourseController`
* `SubjectLevelController`
* `ContentController`

## 6. Évaluation et quiz

Modules : `evaluation`, `quiz`, `assignment`

Ce module gère le cycle complet de l’évaluation des étudiants.

### Entités principales

* `Exam`
* `Grade`
* `Quiz`
* `QuizAttempt`
* `QuizQuestion`

### APIs

* `ExamController`
* `GradeController`
* `AssignmentController`
* `QuizController`

## 7. Gamification et progression

Modules : `progress`, `engagement`

Ce module propose des indicateurs d’engagement adaptés à l’âge des étudiants afin de maintenir leur motivation et leur concentration.

### Entités principales

* `StudentProgress`
* `StudentModuleProgress`
* `LearningPath`

### APIs

* `ProgressController`
* `EngagementController`
* `AdminAchievementController`

## 8. Communication en temps réel et feedback

Modules : `communication`, `feedback`, `notification`

### Entités principales

* `Review`
* `Complaint`
* `SessionLog`
* `Notification`
* `NotificationPreference`

### APIs

* `MessageController`
* `ConversationController`
* `CourseGroupController`
* `FeedbackController`

## 🎨 Architecture frontend et Mirai Design System

L’application Angular 18 utilise une bibliothèque de composants personnalisés au lieu de s’appuyer sur des frameworks génériques comme Material ou Bootstrap.

Cette approche permet d’obtenir une expérience utilisateur moderne, fluide, cinématique et accélérée matériellement.

## Routage et portails

L’application utilise le lazy loading afin d’isoler cinq portails principaux :

* `/public` : pages publiques, authentification et consultation du catalogue de cours
* `/student` : tableau de bord étudiant, assistant IA et parcours d’apprentissage
* `/professor` : tableau de bord professeur, gestion des séances et portefeuille
* `/parent` : tableau de bord parent, changement d’enfant et suivi financier
* `/admin` : console SuperAdmin pour les finances, la gestion des utilisateurs et les règles système

## Bibliothèque de composants

Dossier : `shared/components/`

La bibliothèque contient plus de 55 composants UI personnalisés, stylisés avec Tailwind CSS v3.

### Widgets complexes

* `ai-companion`
* `finance-chart-card`
* `booking-modal`
* `message-thread`
* `conversation-list`
* `settings-shell`
* `activity-feed`

### Présentation des données

* `card-grid`
* `stat-card`
* `pagination`
* `capacity-indicator`
* `circular-progress`

### Mécanismes de feedback

* `toast`
* `modal`
* `confirm-dialog`
* `skeleton`
* `empty-state`
* `level-up-popup`

### Formulaires et composants de base

* `input`
* `select`
* `textarea`
* `checkbox`
* `toggle`
* `file-upload`
* `avatar`
* `status-badge`

## Animation et visualisation

### Animations Lottie

Le projet utilise `@lottiefiles/dotlottie-web` pour afficher des animations vectorielles performantes, comme :

* `Fire.lottie`
* `Level up animation.lottie`
* `AI robo.lottie`

### Transitions avancées

GSAP est intégré pour gérer des transitions d’interface basées sur des timelines.

### Tableaux de bord

Chart.js et ng2-charts sont utilisés pour afficher des analyses financières et des indicateurs d’engagement.

## 🔐 Sécurité, conformité et intégrité des données

### Autorisation JWT stateless

Le projet utilise des access tokens à durée de vie courte, associés à des contextes stricts via `@AuthenticationPrincipal`.

### Verrouillage optimiste

Les annotations JPA `@Version` protègent les tables sensibles, comme `Wallet` et `Booking`, contre les problèmes de concurrence, les conflits de réservation et les doubles dépenses.

### Nettoyage des entrées utilisateur

JSoup avec `Safelist.none` nettoie automatiquement les entrées enrichies afin de prévenir les attaques XSS.

### Validation des fichiers par magic bytes

Apache Tika intercepte les fichiers multipart uploadés afin de vérifier leur véritable type MIME et rejeter les extensions falsifiées.

### Migrations de base de données

Flyway assure un versionnement strict des migrations, de `V000` à `V150+`, afin de garantir la reproductibilité du schéma sur différents environnements.

## 🚀 Guide de développement local

## Prérequis

* JDK 17
* Node.js v18 ou supérieur
* Maven
* MySQL 8.0 ou supérieur

## 1. Préparation de la base de données

Assurez-vous qu’une instance MySQL locale fonctionne sur le port `3306`.

```sql
CREATE DATABASE br_edu;
```

Flyway exécutera automatiquement les scripts DDL de création du schéma au démarrage de l’application.

## 2. Initialisation du backend

```bash
cd backend

# Compilation du projet
# Cette étape déclenche la génération de code Lombok et MapStruct
mvn clean compile

# Lancement de l'application
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

Documentation interactive des APIs Swagger :

```text
http://localhost:8080/swagger-ui.html
```

## 3. Initialisation du frontend

```bash
cd frontend
npm install
npm start
```

Application web :

```text
http://localhost:4200
```

Sandbox des composants UI :

```text
http://localhost:4200/dev/showcase
```

## 🧩 Règles strictes de développement

Afin de préserver l’intégrité architecturale de la plateforme, les règles suivantes doivent être respectées :

### 1. Ne jamais utiliser directement les primitives HTML dans les templates Angular

Exemples à éviter :

```html
<input>
<button>
```

Il faut utiliser le Mirai Design System, par exemple :

```html
<app-input>
<app-button>
```

### 2. Ne jamais exposer les entités JPA directement dans les contrôleurs REST

MapStruct doit être utilisé pour convertir les entités JPA vers des DTOs basés sur des records Java.

### 3. Ne pas utiliser les enums ordinales

Tous les enums doivent être persistés avec :

```java
@Enumerated(EnumType.STRING)
```

### 4. Utiliser le chargement lazy

Toutes les relations `@ManyToOne` et `@OneToMany` doivent déclarer explicitement :

```java
fetch = FetchType.LAZY
```

## Conclusion

Développé avec passion pour contribuer à l’avenir de l’éducation en Tunisie.
