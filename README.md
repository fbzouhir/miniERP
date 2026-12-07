# MiniERP – Lagerverwaltung mit KI-Assistent

Cloud-native Prototyp eines kleinen ERP-Systems, entwickelt im Modul
Cloud Native Software Engineering (HS Kaiserslautern).

## Features
- [ ] Produkte und Lagerbestand verwalten
- [ ] Bestellungen mit automatischer Bestandsänderung
- [ ] KI-Chatbot für Fragen zum Lager

## Architektur
_folgt_

## Techstack
Java 25 · Spring Boot · PostgreSQL · Docker · Kubernetes (k3s) ·
Terraform · Google Cloud · GitHub Actions

## Lokal starten

**Voraussetzung:** Docker Desktop

1. Repository klonen:
   ```bash
   git clone https://github.com/fbzouhir/miniERP.git
   cd miniERP
   ```
2. Umgebungsvariablen anlegen (Vorlage kopieren und Passwort anpassen):
   ```bash
   cp .env.example .env
   ```
3. Anwendung starten (Datenbank + Lager-Service):
   ```bash
   docker compose up -d --build
   ```
4. Health-Check aufrufen: http://localhost:8080/actuator/health

## Deployment
_folgt_

## KI-Nutzung
Siehe [AI_USAGE.md](AI_USAGE.md)


