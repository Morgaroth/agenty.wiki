Testowe konto:
agent_test_agent / agent123

Jak wynika z [https://github.com/reddit/reddit/wiki/API](https://github.com/reddit/reddit/wiki/API) nie więcej niż 30 zapytań na minute, z oauth2 - 60

# OAuth #

Konfiguracja znajduje się [tutaj](https://www.reddit.com/prefs/apps)

Jak [rzecze dokumentacja](https://github.com/reddit/reddit/wiki/OAuth2#authorization), oauth request powinien wyglądać następująco:

    https://www.reddit.com/api/v1/authorize?client_id=CLIENT_ID&response_type=TYPE& state=RANDOM_STRING&redirect_uri=URI&duration=DURATION&scope=SCOPE_STRING

Czyli przykładowe zapytanie powinno wyglądać następująco: 

    https://www.reddit.com/api/v1/authorize?client_id=_TAqSpN5lNWx5w&response_type=code&state=random123&redirect_uri=http://127.0.0.1/&duration=permanent&scope=identity,edit,flair,history,modconfig,modflair,modlog,modposts,modwiki,mysubreddits,privatemessages,read,report,save,submit,subscribe,vote,wikiedit,wikiread

Jak się to kliknie, to w query do 127.0.0.1 dostnaiemy coś w stylu:

    http://127.0.0.1/?state=random123&code=0oV3dJirJbF40rqXdH0X82THI_M

Następnie z tym [idziemy po token](https://github.com/reddit/reddit/wiki/OAuth2#token-retrieval-code-flow)

Post:

    curl -u _TAqSpN5lNWx5w:Rm6MjKxE831a6GErj1f9kl61FHU --data "grant_type=authorization_code&code=0oV3dJirJbF40rqXdH0X82THI_M&redirect_uri=http://127.0.0.1/" https://www.reddit.com/api/v1/access_token

gdzie -u user:pass to nasze client id i secret z apki.

W zwrotce dostaniemy json z access_token (np. 39844846-OhiUCniqCk8vscuekQ2vqSXXmQE) który możemy wykorzystać dalej:

    curl -H 'Authorization: bearer 39844846-OhiUCniqCk8vscuekQ2vqSXXmQE' \
	"https://oauth.reddit.com/api/v1/me"

Co zwróci nam piękny json. Należy zwrócić uwagę na dziwny header i adres.

# Dane z subreddit europe #

## Lista postów ##
Niepotrzebujemy authentykacji aby pobrać json z najnowszymi danymi:

    http://www.reddit.com/r/europe.json?limit=100&sort=hot

w zwrotce, w data.children.data.id znajduje się id danego posta.

## Lista komentarzy ##
Korzystając z podanego id możemy pobrać komentarze do posta:

    http://www.reddit.com/r/europe/comments/37aq8b.json

Komentarze będą mieć `author`, dodatkowo w `replies` będzie zagnieżdżona struktura odpowiedzi na komentarze. 

## Komentarze użytkownika ##
Bez autentykacji możemy również pobrać komentarze konkretnego użytkownika:

   http://www.reddit.com/user/USERNAME.json




 