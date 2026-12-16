# Configurar o Firebase

Os arquivos de configuração do Firebase versionados neste repositório
(`lib/firebase_options.dart`, `android/app/google-services.json`,
`ios/Runner/GoogleService-Info.plist`, `firebase.json`, `.firebaserc` e as cópias em
`historias_admin/` e `temp/`) contêm **valores fictícios** (`projeto-exemplo`,
`AIzaSy_CHAVE_FICTICIA_EXEMPLO_...`).

Para rodar o app com o seu projeto Firebase, gere os arquivos reais localmente:

```bash
dart pub global activate flutterfire_cli
flutterfire configure --project=<seu-projeto-firebase>
```

Não faça commit dos arquivos gerados (eles já estão no `.gitignore`; se o Git ainda os
mostrar como modificados, use `git update-index --skip-worktree <arquivo>`).
