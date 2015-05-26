Testowe konto:
agent_test_agent / agent123

Jak wynika z [https://github.com/reddit/reddit/wiki/API](https://github.com/reddit/reddit/wiki/API) nie więcej niż 30 zapytań na minute, z oauth2 - 60

# OAuth #

Konfiguracja znajduje się [tutaj](https://www.reddit.com/prefs/apps)

Jak [rzecze dokumentacja](https://github.com/reddit/reddit/wiki/OAuth2#authorization), oauth request powinien wyglądać następująco:
    https://www.reddit.com/api/v1/authorize?client_id=CLIENT_ID&response_type=TYPE& state=RANDOM_STRING&redirect_uri=URI&duration=DURATION&scope=SCOPE_STRING

Czyli przykładowe zapytanie powinno wyglądać następująco: 
https://www.reddit.com/api/v1/authorize?client_id=_TAqSpN5lNWx5w&response_type=code&state=random123&redirect_uri=http://127.0.0.1/&duration=permanent&scope=identity,edit,flair,history,modconfig,modflair,modlog,modposts,modwiki,mysubreddits,privatemessages,read,report,save,submit,subscribe,vote,wikiedit,wikiread


 