HTML (Hyper Text Markup Language) è il linguaggio standard per la creazione delle pagine Web (collegamento fra documenti).

Queste pagine web si creano tramite l'uso di diversi elementi, ogni elemento può possedere degli attributi (utili per specificare il file), per inserirli esistono due diversi percorsi:

1. Percorso relativo: inserire qualcosa di salvato sul computer
2. Percorso assoluto: inserire qualcosa tramite il link dal browser

**Struttura di una pagina HTML:**

``<html>``

``<head>``

``<title>Titolo della pagina</title>``

``</head>``

``<body>``

``<h1>Intestazione</h1>``

``<p>Paragrafo</p>``

``<p>Secondo paragrafo</p>``

``</body>``

``</html>``

**Elementi di una pagina HTML:**

> Tag per dividere il testo alla riga sotto:

`<div>TESTO</div>`

> Tag per dividere il testo sulla stessa riga:

`<span>TESTO</span>`

> Come inserire un ELENCO:

`<ul>`

`<li>Testo</li>`

`</ul>`

> Come IDENTIFICARE:

`<id="NomeIdentificazione">`

> Come inserire un LINK:

`<a href="URL">TESTO</a>`

> Come inserire IMMAGINI:

`<img src="NOME IMMAGINE.jpg" alt="TESTO IMMAGINE" width="NUMERO" height="NUMERO">`

In alternativa:

`alt=` 

(alternativo) è una descrizione dell'immagine, nel caso l'immagine non si possa vedere.

> Come aggiungere uno STILE (font, larghezza, altezza, colore):

`"style": permette di definire alcuni parametri che verranno poi applicati nel documento
<style="...."> `

> Come inserire un BOTTONE:

`<button>Testo</button>`

Per utilizzare il bottone:

`<botton onclick="aggiungi ()">AGGIUNGI</button>`

> Come aggiungere una FUNZIONE:

`<script>`

`function () {`

`Inserisci una funzione`

`}`

`</script>`

Esempi di funzione da inserire:

`alert("ATTENZIONE !!!");`

`var nomevariabile = document.getElementById("NomeIdentificazione");`

`var nomevariabile = prompt("Inserisci oggetto");`

`nomevariabile.innerHTML += "<comando>""</comando>";`


