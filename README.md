# Office Troubleshooting Script

Este repositório contém um **script em Batch (.bat)** desenvolvido por **Alan Kordel** para **diagnóstico e reparo do Microsoft Office 365** em ambientes Windows.

## 📖 Funcionalidades

- Detecta versão e arquitetura do Microsoft Office instalado (32/64 bits).
- Gera logs em `C:\TEMP\OfficeScriptLog.txt` com:
  - Data e hora da execução
  - Usuário logado
  - Versão do script
  - Versão do Office
  - Arquitetura (x86/x64)
- Inclui rotinas de **reparo completo**, **desinstalação** e **troubleshooting**.
- Utiliza ferramentas oficiais da Microsoft, como:
  - **Office Deployment Tool (ODT)**
  - Instalador do **novo Outlook** para Windows.

## 🔧 Uso

1. Baixe/clique no arquivo `OfficeTroubleshootingScript.bat`.
2. Execute-o como **Administrador** para todas as funções.
3. Os resultados ficam registrados em `C:\TEMP\OfficeScriptLog.txt`.

## 👤 Autoria

Script desenvolvido por:  
**Alan Kordel**  
📧 `alan-kordel@outlook.com`

## 📜 Licença

Disponibilizado para uso livre e fins de estudo/documentação.
