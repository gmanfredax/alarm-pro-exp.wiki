
# Guida per aggiungere nuove schede di espansione CAN
--
 
Questa guida riassume i passaggi necessari per integrare nuove schede di espansione sul bus CAN della centrale **Alarm Pro**. Si
parte dal presupposto che la centrale utilizzi il firmware ESP32 presente in questa repository e che ogni scheda di espansione
di riferimento usi un microcontrollore con stack CAN compatibile (es. STM32F103, ma la procedura è simile per altre MCU).
 
## 1. Definire l'identità del nuovo modello
 
1. Apri [`include/can_bus_protocol.h`](../include/can_bus_protocol.h).
2. Aggiungi un nuovo identificatore di modello `CAN_PROTO_MODEL_*` unico (16 bit). Consigliamo di usare il formato `0xMMVV`,
dove `MM` è un codice modello progressivo e `VV` la revisione hardware.
3. Condividi questo valore con il firmware della scheda (campo `can_proto_info_t.model`) e con l'eventuale documentazione.
 
> **Suggerimento:** mantieni un elenco dei modelli assegnati per evitare collisioni. L'ID `CAN_PROTO_PROTOCOL_VERSION` deve
> rimanere invariato salvo breaking change del protocollo.
 
## 2. Adattare il firmware della centrale
 
1. Se la scheda espone un numero di ingressi/uscite diverso, nessun cambiamento è richiesto: la centrale memorizza e mostra i
valori annunciati nel pacchetto `CAN_PROTO_MSG_INFO` (vedi `can_master_handle_info()` in
[`main/can_master.c`](../main/can_master.c)).
2. Se vuoi distinguere graficamente o applicativamente il nuovo modello, intercetta l'ID nella logica di alto livello. Ad
esempio puoi usare [`roster_node_to_json()`](../main/roster.c) per aggiungere metadati specifici in JSON e mostrarli nella
web UI.
3. Qualora la nuova scheda supporti comandi supplementari oltre a quelli standard (`OUTPUT_COMMAND`, `IDENTIFY`, `TEST_TOGGLE`),
estendi gli handler nel master e allinea la documentazione API (`docs/API.md`). Ricordati di mantenere la compatibilità con
i messaggi esistenti.
 
## 3. Creare/portare il firmware della scheda
 
Prendi come riferimento la cartella [`exp_board`](../exp_board/) per un progetto STM32CubeIDE.
 
1. Duplica la struttura `Core/Inc` + `Core/Src` e rinominala se necessario.
2. Aggiorna `Core/Src/can_app.c`:
- imposta `NODE_ID_DEFAULT` in base all'indirizzamento scelto;
- sostituisci `CAN_PROTO_MODEL_IO8R8_V1` con il nuovo ID;
- aggiorna `EXP_BOARD_INPUT_COUNT` / `EXP_BOARD_OUTPUT_COUNT` con il numero reale di I/O;
- implementa eventuali funzioni custom per nuovi messaggi.
3. Aggiorna `hw_profile.c` / `hw_profile.h` per mappare i pin della tua scheda (ingressi, uscite, LED, ecc.).
4. Se il microcontrollore è diverso dallo STM32F103:
- ricrea la parte di inizializzazione periferiche (clock, CAN, GPIO) usando gli strumenti del vendor;
- assicurati che il driver CAN lavori a **250 kbit/s** (o alla velocità impostata nel master) e utilizzi frame standard da 11 bit.
5. Invia periodicamente i messaggi `HEARTBEAT`/`IO_REPORT` e rispondi a `SCAN_REQUEST`, `IDENTIFY`, `TEST_TOGGLE` come nello
scheletro fornito.
 
--
## 3bis. Come funziona l'assegnazione dinamica dell'ID
 
- Le schede senza ID (ovvero con `NODE_ID_DEFAULT = 0`) inviano periodicamente un frame su `CAN_PROTO_ID_BROADCAST_ADDR_REQ`
contenente la versione di protocollo e 7 byte del proprio identificativo hardware (derivato dal valore unico dell'MCU).
- La centrale riceve la richiesta, prova a ricondurla a un UID già conosciuto (`roster_assign_node_id_from_uid()`) e, se serve,
assegna il primo ID libero. La risposta viene pubblicata come frame broadcast su `CAN_PROTO_ID_BROADCAST_ADDR_ASSIGN` con lo
stesso UID e il nuovo `node_id`.
- Al ricevimento del frame di assegnazione, la scheda salva il nuovo ID, pubblica immediatamente `INFO` e `HEARTBEAT` e inizia a
comportarsi come un nodo normale. In caso di reboot la scheda invierà di nuovo la richiesta ma riceverà lo stesso ID.

 
## 4. Validare l'integrazione
 
1. Collega la nuova scheda al bus CAN e assicurati che l'ID nodo sia unico.
2. Avvia la centrale e usa la pagina di configurazione o la web UI admin per lanciare una scansione (`/api/can/scan`).
3. Controlla che il nodo compaia nell'elenco con il modello corretto e che gli I/O siano aggiornati.
4. Testa i comandi:
- `POST /api/can/{node_id}/outputs` per forzare le uscite;
- `POST /api/can/{node_id}/identify` per verificare LED/buzzer;
- eventuali API personalizzate aggiunte al punto 2.
5. Aggiorna la documentazione tecnica o i fogli di configurazione con il nuovo modello e le sue caratteristiche.
 
## 5. Manutenzione futura
 
- Versiona il firmware della scheda (`can_proto_info_t.firmware`) così da poter rilevare aggiornamenti lato centrale.
- Se modifichi il protocollo, incrementa `CAN_PROTO_PROTOCOL_VERSION` e gestisci il fallback nelle versioni precedenti.
- Mantieni sincronizzati i file condivisi tra centrale e schede (es. `can_bus_protocol.h`) copiandoli dalla repo principale.
 
Seguendo questi passaggi potrai aggiungere nuove espansioni mantenendo il bus CAN consistente e facilmente diagnosticabile.

