OONI Probe, issu de l'Open Observatory of Network Interference (une
communauté du projet Tor), mesure les interférences réseau : quels sites et
services sont bloqués ou joignables depuis une connexion donnée. Les mesures
publiées forment OONI Explorer, le jeu de données ouvert de la censure à
travers le monde.

Ce paquet exécute OONI Probe comme service système planifié sur votre
serveur : à intervalle régulier, il teste un nombre borné d'URL depuis ce
seul réseau, puis publie des résultats anonymisés vers OONI. Il n'inspecte
pas le trafic d'autrui, n'ouvre aucun port et n'a pas d'interface web. La
configuration par défaut exécute la suite websites deux fois par jour avec
un plafond d'URL ; les tests de débit sont désactivés pour que le trafic de
fond reste modeste.
