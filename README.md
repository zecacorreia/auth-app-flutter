# Aplicativo Mobile

## Descrição do Projeto
Este repositório contém o código-fonte de uma aplicação móvel desenvolvida como parte das atividades avaliativas de nível superior. O objetivo principal deste projeto é demonstrar a implementação prática de um sistema de autenticação robusto utilizando Flutter e integração com serviços de backend.

## Tecnologias Utilizadas
* **Linguagem:** Dart
* **Framework:** Flutter
* **Backend:** Firebase (Auth, Firestore, Storage)
* **Gerenciamento de Dependências:** Pub

## Pré-requisitos
Para executar este projeto localmente, certifique-se de ter as seguintes ferramentas instaladas em seu ambiente de desenvolvimento:

* Flutter SDK (Versão estável mais recente)
* Dart SDK
* Android Studio ou VS Code
* Emulador Android ou dispositivo físico configurado
* Xcode (apenas para desenvolvimento iOS em macOS)

## Configuração do Ambiente

Devido a políticas de segurança, os arquivos de configuração contendo chaves de API e credenciais não estão incluídos neste repositório. Para executar o projeto, siga os passos abaixo:

### 1. Instalação de Dependências
Na raiz do projeto, execute o seguinte comando para baixar as bibliotecas necessárias:

```bash
flutter pub get
```

###  2. Configuração do Firebase

Este projeto requer arquivos de configuração do Firebase que são gerados no console do Firebase.

1. Crie um projeto no Console do Firebase.
2. Adicione os aplicativos (Android, iOS, Web) ao projeto criado.
3. Baixe e posicione os arquivos de configuração nos diretórios apropriados:
    - Android: Coloque o arquivo google-services.json em android/app/.
    - iOS: Coloque o arquivo GoogleService-Info.plist em ios/Runner/.
    - Dart/Flutter: Gere o arquivo firebase_options.dart utilizando a CLI do FlutterFire e posicione-o na pasta lib/.

## Compilação e Execução

Para iniciar a aplicação em modo de desenvolvimento (debug), utilize o comando:
```bash
flutter run
```

Para gerar uma versão de produção (APK) para Android:
```bash
flutter build apk --release
```

## Estrutura do Projeto

A estrutura de diretórios segue o padrão do framework Flutter:
- lib/: Contém o código-fonte principal em Dart.
- android/: Código nativo e configurações para Android.
- ios/: Código nativo e configurações para iOS.
- web/: Ativos e configurações para a versão web.
- test/: Testes unitários e de widget.