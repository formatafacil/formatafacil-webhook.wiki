# Instalação

## Configurando apache

    $ cat /etc/apache2/sites-available/formatafacil.conf 
    <VirtualHost *:80>
      ServerName 146.148.88.138
      SetEnv LANG en_US.UTF-8
      # !!! Be sure to point DocumentRoot to 'public'!
      DocumentRoot /var/www/formatafacil/public    
      <Directory /var/www/formatafacil/public>
         # This relaxes Apache security settings.
         AllowOverride all
         # MultiViews must be turned off.
         Options -MultiViews
         # Uncomment this if you're on Apache >= 2.4:
         Require all granted
      </Directory>
    </VirtualHost>

## Criando o projeto

- cd /var/www
- sudo git clone https://github.com/edusantana/formatafacil-webhook formatafacil
- sudo chown www-data -R formatafacil
- sudo chgrp www-data -R formatafacil
- sudo chmod ug+rw -R formatafacil

## Árvore do projeto

    $ tree
    .
    ├── app.rb
    ├── bare
    │   └── edusantana
    │       └── formatafacil-artigo
    │           ├── branches
    │           ├── config
    │           ├── description
    │           ├── FETCH_HEAD
    │           ├── HEAD
    │           ├── hooks
    │           │   ├── applypatch-msg.sample
    │           │   ├── commit-msg.sample
    │           │   ├── post-update.sample
    │           │   ├── pre-applypatch.sample
    │           │   ├── pre-commit.sample
    │           │   ├── prepare-commit-msg.sample
    │           │   ├── pre-push.sample
    │           │   ├── pre-rebase.sample
    │           │   └── update.sample
    │           ├── info
    │           │   └── exclude
    │           ├── objects
    │           │   ├── info
    │           │   └── pack
    │           │       ├── pack-2908223339f58f758590ebe42eb4ac59a19c8b06.idx
    │           │       └── pack-2908223339f58f758590ebe42eb4ac59a19c8b06.pack
    │           ├── packed-refs
    │           └── refs
    │               ├── heads
    │               └── tags
    ├── config.ru
    ├── Gemfile
    ├── Gemfile.lock
    ├── LICENSE
    ├── pids
    ├── public
    │   ├── arquivo.txt
    │   └── artigo
    │       └── edusantana
    │           └── formatafacil-artigo
    │               ├── artigo.aux
    │               ├── artigo.idx
    │               ├── artigo.log
    │               ├── artigo.md
    │               ├── artigo.pdf
    │               ├── artigo.tex
    │               ├── artigo.yaml
    │               ├── bibliografia.md
    │               ├── config
    │               │   ├── 1-configuracoes-gerais.yaml
    │               │   ├── abstract.md
    │               │   └── resumo.md
    │               ├── README.md
    │               └── texput.log
    ├── README.md
    └── tmp