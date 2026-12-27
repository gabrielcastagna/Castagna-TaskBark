# Teste experimental do Castagna Smooth

## Artefato

O workflow `Castagna validation` anexa `castagna-smooth-win11-x64-<commit>` somente em pushes para `castagna`, depois de formato, Clippy, testes e compilação passarem. PRs não publicam artefatos. O ZIP contém `smooth.exe` e `BUILD-INFO.txt` com repositório, branch, commit, versão e SHA-256. A retenção configurada é de 14 dias.

O fork está público. Um artifact de Actions não é um GitHub Release, mas o download segue o acesso de leitura ao repositório; não deve ser tratado como privado. Esta etapa não publicará releases. O workflow `release.yml` continua aceitando tags `v*`; o ambiente `castagna-release` só exige aprovação se os revisores obrigatórios estiverem configurados nas opções remotas do GitHub. Não crie nem envie tags até essa configuração ser conferida.

## Baixar e conferir

1. No GitHub, abra **Actions → Castagna validation**, selecione a execução para o commit exibido em `BUILD-INFO.txt` e baixe o artefato `castagna-smooth-win11-x64-<commit>`.
2. Extraia o ZIP e valide o hash do executável com `sha256=` em `BUILD-INFO.txt`:

   ```powershell
   $expected = ((Get-Content .\BUILD-INFO.txt | Where-Object { $_ -like 'sha256=*' }) -replace '^sha256=', '').Trim().ToLowerInvariant()
   $actual = (Get-FileHash -LiteralPath .\smooth.exe -Algorithm SHA256).Hash.ToLowerInvariant()
   if ($actual -ne $expected) { throw 'SHA-256 não confere; não execute o arquivo.' }
   $actual
   ```

3. Faça uma verificação sob demanda no ESET. Use **Scan with ESET** no menu de contexto do arquivo, se disponível. Como alternativa, no ESET abra **Computer scan → Advanced scans → Custom scan** e selecione `smooth.exe`. Não crie exclusões. Se o ESET ou o Windows bloquear o arquivo, não execute nem contorne o bloqueio.

## Abrir em modo experimental

Abra PowerShell na pasta extraída e execute:

```powershell
.\smooth.exe --try
```

O código atual documenta `--try` como execução ao lado da barra do Windows, sem ocultá-la nem assumir as teclas do sistema. Não use `--install`; não é necessário para esse teste. `--try` não configura inicialização automática.

Windhawk pode aplicar mudanças visuais à barra original. O modo experimental deixa a barra original presente, então pode haver elementos duplicados ou sobrepostos. Comece observando o comportamento com as configurações atuais. Se houver conflito visual ou de interação, encerre o Smooth e mantenha a barra normal; não é necessário remover Windhawk.

## Encerrar e recuperar

Em outro PowerShell na mesma pasta, execute:

```powershell
.\smooth.exe --quit
```

O modo `--try` não oculta a barra do Windows. Se, por algum motivo, tiver sido iniciada uma sessão normal e a barra estiver oculta, use `smooth.exe --restore` na pasta do executável. O teste não exige privilégios administrativos.

## Estado atual

Este documento descreve o artefato que será criado pelo próximo run válido após a mudança do workflow. Ainda não há novo ZIP nem SHA-256 para registrar; ambos serão específicos do commit que a CI compilar.
