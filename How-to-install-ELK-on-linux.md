# Configuration de ELK
## SSH
### Installer SSH
**Ecrire les commandes suivantes :**

`apt update`

`apt install ssh -y`

### Configurer SSH
**Dans le fichier /etc/ssh/sshd_config changer les lignes suivantes, en tapant les commandes suivantes :**

`nano /etc/ssh/sshd_config`

```
#Port 22  >>> Port 5690
#PermitRootLogin prohibit-password   >>>   PermitRootLogin yes
```
## ELK
### Installer ELK
`wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -`

`sudo apt-get install apt-transport-https`

`echo "deb https://artifacts.elastic.co/packages/7.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-7.x.list`

`sudo apt-get update -y && sudo apt-get install elasticsearch`

### Configurer ELK
**1. Dans le fichier `/etc/elasticsearch/jvm.options` changer ces lignes :**

`nano /etc/elasticsearch/jvm.options`

**Avant (1go)**

```
-Xms1g
-Xmx1g
```

**Après (512 mo)**

```
-Xms512m
-Xmx512m
```

**2. Ecrire ces lignes :**

`systemctl start elasticsearchrch/jvm.options`

`sudo systemctl start elasticsearchrch`

**3. Effectuer un test en écrivant cette ligne :**

`curl localhost:9200`

**Le résultat devrait être le suivant :**
```
{
  "name" : "debian",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "XD2lrnjRQ-yOqzF1oZsuGQ",
  "version" : {
    "number" : "7.17.9",
    "build_flavor" : "default",
    "build_type" : "deb",
    "build_hash" : "ef48222227ee6b9e70e502f0f0daa52435ee634d",
    "build_date" : "2023-01-31T05:34:43.305517834Z",
    "build_snapshot" : false,
    "lucene_version" : "8.11.1",
    "minimum_wire_compatibility_version" : "6.8.0",
    "minimum_index_compatibility_version" : "6.0.0-beta1"
  },
  "tagline" : "You Know, for Search"
}
```

**4. Ecrire les lignes suivantes :**

`systemctl enable elasticsearch`

`sudo apt install kibana -y`

**5. Editer le fichier /etc/kibana/kibana.yml en enlevant les # et en changeant localhost en 0.0.0.0 :**

**Avant :**
```
#server.host: "localhost" 
#elasticsearch.hosts: ["http://localhost:9200"]
```

**Après :**
```
server.host: 0.0.0.0
elasticsearch.hosts: ["http://localhost:9200"]
```
## Kibana
### Installer et vérifier l’installation de Kibana
**1. Ecrire ces commandes :**
```
systemctl start kibana
systemctl enable kibana
sudo apt-get install default-jre -y
```

**2. Puis vérifier que java est bien installé en écrivant :**

`java -version`

**Le résultat devrait être le suivant :**
```
openjdk version "11.0.7" 2020-04-14
...
```
## Logstash
### Installer Logstash
**1. Installer Logstash avec les commandes suivantes :**

`sudo apt-get install logstash`

`systemctl start logstash`

`systemctl enable logstash`

**Exemple de configuration Logstash (avec apache2)**
**1. Installer apache2 et l’utilisateur Logstash :**

`apt-get install -y apache2`

`sudo systemctl start apache2`

`sudo usermod -aG adm logstash`

**2. Créer le fichier /etc/logstash/conf.d/apache.conf et le remplir avec les lignes suivantes :**

`nano /etc/logstash/conf.d/apache.conf`
```
input {
    file { path => "/var/log/apache2/access.log" }
}
filter {
    grok {
        match => { "message" => "%{COMBINEDAPACHELOG}" }
    }

    date {
        match => [ "timestamp", "dd/MMM/yyyy:HH:mm:ss Z" ]
    }

    mutate {
        convert => {
            "response" => "integer"
            "bytes" => "integer"
        }
    }
}
output {
    elasticsearch {
         hosts => "localhost:9200"
         index => "apache-%{+YYYY.MM.dd}"
    }
}
```
**3. Finalement, écrire ces dernières commandes :**

`systemctl stop logstash`

`sudo /usr/share/logstash/bin/logstash --path.settings /etc/logstash -f /etc/logstash/conf.d/apache.conf -t`

`systemctl start logstash`

**4. Index Patterns**

**Rendez-vous ensuite sur Kibana depuis l'url `http://localhost:5601/`. Pour visualiser notre index, allez sur le menu à gauche et cliquez sur "Stack Management" :**
 
![image](https://github.com/WMaksim10/Scripts/assets/91484236/3b339dac-1af3-4244-9b82-36cbdd886dbc)
 

**Par la suite, vous devez ajouter un pattern index dans kibana afin de prendre en considération vos index quotidiens Apache récupérés par elasticsearch. Cliquez sur "Index Patterns" sur le volet à gauche et cliquez sur le bouton "Create index pattern" :**

![image](https://github.com/WMaksim10/Scripts/assets/91484236/4dbf6549-8851-43a3-b012-3517e60641e1)


**Dans notre cas le préfix de nos indexs apache est "apache-", donc le pattern index à créer dans kibana sera `apache-*` :**

![image](https://github.com/WMaksim10/Scripts/assets/91484236/77528b71-3f55-4dbd-abfb-f5ad4a7666b5)


**Cliquez ensuite sur "Next Step". Ensuite il nous demande par quel moyen il doit gérer le filtre temporel (timestamp). Ce filtre est utile pour filtrer et affiner nos données par plage horaire. Nous avions prévu le coup sur notre configuration logstash en créant un champ @timestamp, et c'est celui là qu'on sélectionnera :**

![image](https://github.com/WMaksim10/Scripts/assets/91484236/d0a6959d-160c-4613-a867-4dad36c1defa)


**Enfin, cliquez sur le bouton "Create index pattern" et vous verrez apparaître tous vos champs :**

![image](https://github.com/WMaksim10/Scripts/assets/91484236/03c69cd1-c36b-4b5a-9b4d-14f591e8b6f9)


### Découvrir vos logs
**Pour découvrir vos logs, sur le menu à gauche cliquez sur Discover :**

![image](https://github.com/WMaksim10/Scripts/assets/91484236/26d6d4f9-8513-40c6-b6c3-3259ed73f85b)

 
**Ensuite, Faites quelques visites depuis votre navigateur sur la page d'accueil d'apache http://localhost/ et revenez sur la page de discover :**

![image](https://github.com/WMaksim10/Scripts/assets/91484236/580c30b3-30d9-46d7-8595-88b21a93e2e3)


**Vous avez également la possibilité de filtrer vos logs par champ depuis la barre de recherche du Discover :**

![image](https://github.com/WMaksim10/Scripts/assets/91484236/a88b789e-c11a-4af0-a376-0690a0a1f348)

 
_**Exemple : "response : 404" pour n'afficher que les requêtes en erreur 404.**_

## Source

**J’ai surtout utilisé ce site :**

> **Chapitre 1 :**
https://devopssec.fr/article/installation-configuration-elk

> **Chapitre 2 :**
https://devopssec.fr/article/utilisation-stack-elk-logs-apache


***
