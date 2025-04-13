1. Beispiel: Datenbank-Abfrage im Spring Boot Backend
Angenommen, du hast eine Mitarbeiter-Tabelle in der Datenbank.

🔹 a) Datenmodell (Entity)
java
Copy
Edit
// backend/src/main/java/com/example/zeiterfassung/model/Mitarbeiter.java
package com.example.zeiterfassung.model;

import jakarta.persistence.*;

@Entity
public class Mitarbeiter {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String vorname;
    private String nachname;
    private String email;

    // Getter & Setter
}
🔹 b) Repository (für DB-Zugriff)
java
Copy
Edit
// backend/src/main/java/com/example/zeiterfassung/repository/MitarbeiterRepository.java
package com.example.zeiterfassung.repository;

import com.example.zeiterfassung.model.Mitarbeiter;
import org.springframework.data.jpa.repository.JpaRepository;

public interface MitarbeiterRepository extends JpaRepository<Mitarbeiter, Long> {
}
🔹 c) REST Controller (API-Endpoint)
java
Copy
Edit
// backend/src/main/java/com/example/zeiterfassung/controller/MitarbeiterController.java
package com.example.zeiterfassung.controller;

import com.example.zeiterfassung.model.Mitarbeiter;
import com.example.zeiterfassung.repository.MitarbeiterRepository;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/mitarbeiter")
@CrossOrigin(origins = "*") // wichtig, wenn Frontend auf anderem Port läuft
public class MitarbeiterController {

    private final MitarbeiterRepository repository;

    public MitarbeiterController(MitarbeiterRepository repository) {
        this.repository = repository;
    }

    @GetMapping
    public List<Mitarbeiter> getAllMitarbeiter() {
        return repository.findAll();
    }

    @PostMapping
    public Mitarbeiter addMitarbeiter(@RequestBody Mitarbeiter mitarbeiter) {
        return repository.save(mitarbeiter);
    }
}
✅ Jetzt verfügbar: GET /api/mitarbeiter und POST /api/mitarbeiter

💬 2. API Calls vom Frontend (Electron / Node.js)
Im Frontend kannst du HTTP-Anfragen mit fetch oder Axios senden.

Beispiel: Abrufen aller Mitarbeiter
javascript
Copy
Edit
async function fetchMitarbeiter() {
  const res = await fetch("http://localhost:9200/api/mitarbeiter");
  const data = await res.json();
  console.log(data);
}
Beispiel: Mitarbeiter hinzufügen
javascript
Copy
Edit
async function addMitarbeiter() {
  const res = await fetch("http://localhost:9200/api/mitarbeiter", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      vorname: "Max",
      nachname: "Mustermann",
      email: "max@firma.de"
    })
  });

  const data = await res.json();
  console.log("Gespeichert:", data);
}


----

GET	/api/mitarbeiter	Alle Mitarbeiter abrufen<br>
POST	/api/mitarbeiter	Neuen Mitarbeiter anlegen<br>
PUT	/api/mitarbeiter/{id}	Mitarbeiter aktualisieren<br>
DELETE	/api/mitarbeiter/{id}	Mitarbeiter löschen<br>