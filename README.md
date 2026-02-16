# Sessió 2: Xat Interactiu Client-Servidor (TCP)

Aquest projecte implementa un sistema de comunicació **client-servidor** interactiu i persistent utilitzant Sockets TCP en Java. El sistema permet que un client enviï missatges a un servidor, el qual els processa i els retorna fins que es decideix finalitzar la sessió.



## 🛠️ Descripció dels Components

### 1. `InteractiveServer.java`
És el component que roman a l'escolta i processa les peticions.
* **Port:** Escolta pel port `1234`.
* **Flux de dades:**
    * Accepta la connexió del client.
    * Llegeix cadenes de text (Strings) del canal.
    * Retorna la mateixa cadena convertida a **majúscules**.
* **Persistència:** * Si rep la paraula `FI`, tanca la sessió actual i torna a quedar-se a l'espera d'un nou client.
    * No atura l'execució del programa servidor en acabar una sessió.

### 2. `HowlerClient.java`
És la interfície interactiva per a l'usuari.
* **Connexió:** Es connecta a la IP del servidor (normalment `localhost`) i al port `1234`.
* **Flux de dades:**
    * Demana a l'usuari que escrigui text per consola.
    * Envia el text al servidor i n'espera la resposta.
    * Mostra la resposta "escridassada" (en majúscules) per pantalla.
* **Finalització:** Si l'usuari escriu `FI`, el client tanca la connexió i el programa finalitza.

---

## 🚀 Instruccions d'ús

### 1. Compilació
Obre una terminal a la carpeta del projecte i executa:
```bash
javac Interactive