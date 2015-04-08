Algorytm:
- dla wybranego kanału ściągany jest zestaw ostatnich postów wraz z komentarzami
- każdy użytkownik wypowiadający się w komentarzach jest reprezentowany przez aktora
- aktorzy będą połączeni wg udziału w danej dyskusji - w dalszej części będzie analizowany wydźwięk wypowiedzi (pozytywny, negatywny)
- aktorzy identyfikujący się wysokim stopniem połączenia będą grupowani
- dla danych grup będą następnie analizowane inne kanały - tak aby wyszukać grupy użytkowników 
 
Agenci rejestrują się w nadrzędnym agencie w celu dalszej analizy.

Stan/dane agentów będą przechowywane w obiektach mongodb.

Na przykładzie kanału europe:
* pobranie 'gorących' wątków:
    http://www.reddit.com/r/europe/hot.json 
* pobranie komentarzy z danego wątku
    http://www.reddit.com/r/europe/comments/31wdeu/meanwhile_in_warsaw.json
* pobranie wszystkich komentarzy danego użytkownika
    http://www.reddit.com/user/username/comments.json