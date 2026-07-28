##🏆 Code Question 1

--Senza lanciare il codice, riesci a prevedere cosa viene stampato in console?
Quanti oggetti sono stati creati in memoria durante l'esecuzione di questo codice?--

RISPOSTA: in console viene stampato ciò che abbiamo modificato in secondBurger.name= 'Double Cheese Burger'
essendo che abbiamo preso solo il riferimento a quell'oggetto non viene creata una copia allora la modifica anche se non nella variabile alla quale ho assegnato l'oggetto modifica la proprietà essendo un riferimento infatti in memoria viene creato un solo oggetto 

🏆 Code Question 2 
--Senza lanciare il codice, riesci a prevedere cosa viene stampato in console?
Quanti oggetti sono stati creati in memoria durante l'esecuzione di questo codice?--

RISPOSTA: in console viene stampato salad che ha anche modificato l'oggetto principale essendo che lo spreed operator effettua una copia solo del primo livello di un oggetto tutti gli annidamenti li copia per riferimento quindi in memoria ci sono due oggetti con proprietà indipendenti name e weight invece di ingridients nella variabile secondBurger abbiamo il riferimento.

🏆 Code Question 3
--Quanti oggetti sono stati creati in memoria durante l'esecuzione di questo codice?--

RISPOSTA: vengono create 3 copie dello stesso oggetto con structuredClone riusciamo a clonare anche gli annidamenti e complessi ma non le funzioni

🏆 Code Question 4
--Qual è il metodo migliore per clonare l’oggetto chef, e perché?
Qual è il metodo migliore per clonare l’oggetto restaurant, e perché?--

RISPOSTA: per l'oggetto chef il modo migliore è per fiferimento o con lo spreed perché prendono anche le funzioni, poi dipende dai casi essendo un'oggetto con un solo livello dipende da cosa vogliamo ottenere se sono un riferimento oppure una copia con lo spreed
per resturant il modo migliore è structuredClone essendo che nella proprietà openingDate abbiamo new date con structuredClone riusciamo ad ottenere una copia esatta anche della proprietà date cosa che con JSON.parse non otterremmo perché lo convertirebbe in stringa 