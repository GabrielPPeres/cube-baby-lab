# Estado consolidado da pesquisa — 30/11/2026

## Escopo
Pesquisa experimental da Cuvave/M-VAVE Cube Baby original, em unidade própria, para compreender hardware, protocolo, presets, IRs, firmware e DSP. Este relatório complementa as fases 1–3 já registradas. A numeração 4–8 é uma organização editorial desta sessão, não uma versão de software.

## Fases 1–3 (histórico do repositório)
- Bancada TypeScript offline sem dependências npm externas, transportes USB-MIDI, simulado e Bluetooth experimental bloqueado.
- Banco A/B/C de 48 bytes (3 x 16); offsets 13–15 preservados; editor local, backup JSON, logs e read-back.
- Análise estática do CubeSuite Windows: RtMidi, WinMM e SysEx; sem evidência de controle Bluetooth pelo protocolo original.
- 32 testes (26 lab, 6 phase3) aprovados anteriormente; não reexecutados nesta revisão.
- Referências externas Tonehub/cubecontrol e cubecontrol-app preservadas conforme README e CHANGES anteriores.

## Fase 4 — hardware e atualização oficial
- PCB observada: Cube Baby MB V12; marcação U4 W05DA4B2A0; modelo comercial exato ainda desconhecido.
- Pacote examinado localmente: CubeSuite.zip, arquivo CubeSuite/bin/up/cubebaby_A_20220706.up; SHA-256 d99a9bc4ba0636118801b1e3a8d11adadf03831d316c7477af8de015ba5bd743 (conforme relatório estático anterior).
- Cabeçalho CONFIG de 0x100 bytes; payload 0x7B218; CRC-16/CCITT-FALSE 0xACDE registrado como validado. Marcadores HLKJ e PMUCF; compatibilidade de família Smartlink é hipótese; SL6801/SL6806 não confirmados.
- Evidências de código Thumb-2 e instruções FPU single precision; tabela de vetores e base de carregamento candidatas, não um mapa definitivo. Rotinas candidatas a buffer circular e interpolação, sem atribuição confirmada de efeito.
- Strings USB-Audio, USB-Midi e SINCO-CubeBaby.
- Não está comprovada a compatibilidade do pacote A com a unidade V12. Não foi gravado firmware personalizado.

## Fase 5 — USB-MIDI e presets (29/11)
Fonte: log de leitura de presets, 22:45.
- Identidade SINCO-CubeBaby; INFO[0..4] = 0x00000001, 0x00004E3E, 0x00030000, 0x00060000, 0x00069000.
- Duas respostas de leitura do banco A/B/C idênticas. Três presets decodificados em blocos de 16 bytes. Banco de 48 bytes.
- Backup OK registrado pelo script. A operação foi de leitura; restauração/escrita física não foi validada neste registro.
- Os significados completos dos campos INFO não estão confirmados.

## Fase 6 — IRs (29/11, 22:52)
Fonte: cube-baby-ir-backup-20261129-225207.zip, log.txt e ir-bank.bin.
- Oito IRs de 4096 bytes cada, relidos e verificados conforme log; banco concatenado de 32768 bytes.
- SHA-256 do banco, recalculado nesta revisão: f4b1f857da001d1da1e60f086a49eb7f5c4cdacec97d84b748ee887a74b0f59f.
- O backup também inclui device-info.bin e identity.bin; não publicados.
- Formato completo das amostras, taxa efetiva e restauração não comprovados.

## Fase 7 — flash e bootloader (29/11)
- Tentativa de leitura ampla em modo normal (23:14), registrada em cube-baby-flash-probe-20261129-231423.zip: referência IR consistente, mas a primeira região mudou entre leituras; script abortou. Não considerar essa tentativa um dump válido.
- No modo boot, Windows enumerou USB Mass Storage Device (VID:PID 301A:2800); descritor SMTLINK DEVICE 1.00. Flash ID observado: 85-12-85-12.
- Fonte do backup: cube-baby-full-flash-20261129-233722.zip, 23:37. O log registra três regiões distintas com leituras repetidas iguais, duas passagens completas de 524288 bytes e 8/8 CRCs locais/dispositivo iguais.
- Recalculados os hashes dos três arquivos: flash_run1.bin, flash_run2.bin e verified-512KiB.bin são idênticos byte a byte (SHA-256 54b58edfdabcc765bf9555b8d14bb4647c44a0744f1344dfa95ead73d92ee9b5).
- Capacidade física de 512 KiB é inferida pelo ID REMS; região lida de 512 KiB é comprovada. Backup consistente não equivale a recuperação comprovada. Não há teste de restauração integral.

## Fase 8 — RAM (29/11, após backup)
Fonte: captura de console identificada como image(20261130-025310).png.
- Inicialização e consulta de ID retornaram status SCSI 00. Transferência de 36 bytes reconhecida (status 00, transfer 36). Não comprova o conteúdo armazenado na RAM.
- Tentativa de execução retornou status 00, transfer 2 e resposta inesperada; script interrompeu o teste. Nenhum resultado observável de execução foi comprovado.
- CRCs foram coletados antes do teste, não depois; o script anunciou não enviar comandos de erase/escrita de flash. Isso não prova que a flash permaneceu inalterada.
- Comparação importante, entre o backup e o pré-teste:

| Região | Backup 23:37 | Pré-teste de RAM |
| --- | --- | --- |
| 0x000000 | 9E39 | 9E39 |
| 0x010000 | 468B | 468B |
| 0x020000 | 9E48 | 9E48 |
| 0x030000 | AB68 | AB68 |
| 0x040000 | A0C2 | A0C2 |
| 0x050000 | 1D0F | 1D0F |
| 0x060000 | D1BE | D1BE |
| 0x070000 | F96F | C0A6 |

A divergência já existia antes do experimento RAM. Causa desconhecida; não é evidência de dano causado pela tentativa de execução. Pode representar dados mutáveis ou outra diferença na leitura; hipóteses a validar. Não há verificação pós-teste nem confirmação recente de áudio/LEDs/presets.

## Próximas etapas
- [ ] Retornar ao modo normal e verificar inicialização, LEDs, controles, presets A/B/C e áudio.
- [ ] Preservar cópias originais offline, com hashes, sem sobrescrever o backup verificado.
- [ ] Comparar nova aquisição somente leitura com o backup, localizar diferenças e distinguir regiões voláteis/mutáveis de firmware. Não repetir teste RAM automaticamente.
- [ ] Documentar enumeração USB em ambos os modos e identificar o processador e a memória com evidência física/documental.
- [ ] Completar mapa estático de segmentos, referências, rotinas de áudio e efeitos; não pressupor endereços virtuais definitivos.
- [ ] Caracterizar formato dos IRs e mapear parâmetros dos presets com testes controlados.
- [ ] Validar procedimento de recuperação independente antes de qualquer escrita persistente; não assumir que um backup legível permite restaurar.
- [ ] Integrar resultados estáveis no editor local e ampliar testes offline; confirmar Bluetooth separadamente, se viável.
- [ ] Avaliar firmware alternativo somente quando arquitetura, memória, áudio e recuperação estiverem suficientemente compreendidos.

## Inventário local (não publicado)
CubeSuite.zip; fotos e vídeos da placa; cube-baby-analysis.zip; log de presets; backups IR/flash; scripts readonly, ir-backup, flash-probe, boot-id, boot-init, full-flash e ram-probe; capturas de console. O repositório é público, portanto este registro inclui resultados e hashes, não firmware proprietário, dumps binários, IRs, identificadores individuais, caminhos pessoais ou scripts experimentais de baixo nível. A análise não inclui nova execução contra hardware nem novo teste automatizado. As evidências são específicas da unidade examinada.
