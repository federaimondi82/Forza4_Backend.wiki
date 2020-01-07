Forza4_Backend è la parte "server" dell'applicazione mobile del gioco forza4 reperibile tramite il [repository di questo link](https://github.com/federaimondi82/Forza4_mobile.git)


L'applicativo, essendo una applicazione distribuita, si appoggia sul lato server il quale resta in ascolto ad alcune chiamate Rest inviate dalla parte Client; queste chiamate Rest sono per: la registrazione, l'autenticazione e il salvataggio delle partite per eventuali statistiche.
Forza4_Backend è stata sviluppata grazie al framework Spring boot ( Java ) ed esegue delle query ad un DBMS MySql.

Il database è molto semplice, con una sola tabella per la memorizzazione degli utenti e i solo dati,
ecco lo schema fisico:

`
CREATE TABLE user (
  id int(11) PRIMARY KEY AUTO_INCREMENT,
  name varchar(30) ,
  lastname varchar(30) ,
  email varchar(30) ,
  pass varchar(50) ,
  nickname varchar(30) ,
  victory int(10) ,
  losed int(10) ,
  draw int(10) 
) 
`


Basta avviare un DBMS, creare il database ( forza4 ) e inserire la tabella.

