# TicketGuide

Wissensdatenbank für IT-Tickets mit integriertem KI-Chat. Alle Schritte, die man zum Abarbeiten von Tickets braucht, sind an einem Ort gesammelt. Bei Problemfällen hilft eine KI, Fragen schnell zu beantworten.

## Idee

Ich durfte zwei Wochen im IT-Support hineinschnuppern und habe gesehen, dass die Mitarbeiter ihre Abläufe alle selbstständig dokumentieren. Meine Lösung war der TicketGuide: eine einfache Sammlung aller Schritte für eingehende Tickets. Damit Fragen schnell und reibungslos beantwortet werden, habe ich eine KI in die Anwendung integriert.

## Funktionen

- Alle Schritte zum Abarbeiten von Tickets an einem Ort
- KI-Chat, der bei Problemfällen und Fragen zu den Tickets hilft

## Technik

- **Frontend:** HTML und JavaScript (`index.html`)
- **KI:** Claude über die API von Anthropic
- **Serverless-Funktion:** `api/chat.js` auf Vercel, als Vermittler zwischen Frontend und KI-Schnittstelle
- **Backend:** Supabase
- **Hosting:** Vercel, verbunden mit diesem GitHub-Repository

### Ablauf des KI-Chats

```
Browser (index.html)
        |
        v
Serverless-Funktion auf Vercel (api/chat.js)
        |
        v
Claude-API von Anthropic
```

Der API-Schlüssel wird nicht im Browser-Code gespeichert, sondern nur serverseitig in der Funktion verwendet.

## Was ich gelernt habe

- **CORS:** Beim direkten Aufruf der KI-Schnittstelle aus dem Browser kamen CORS-Fehler. Die Lösung war eine eigene Serverless-Funktion auf Vercel, über die alle Anfragen laufen.
- Eine KI in eine eigene Anwendung einbinden
- Deployment mit Vercel und GitHub

## Entwicklung mit KI

Ich habe das Projekt mit Hilfe von Claude entwickelt. Claude nutze ich, um Dinge nachzuvollziehen, weil ich kein klassisches Informatikstudium habe.

## Screenshots

**Startseite**

<img width="1070" height="695" alt="Screenshot 2026-09-21 175134" src="https://github.com/user-attachments/assets/d28095df-9bcb-41c8-bc0c-e7235c2eefdd" />



## Autorin

Najat Bouzerouata, [github.com/NajatBouz](https://github.com/NajatBouz)
