# Permissões e serviços

- MODIFY_AUDIO_SETTINGS: Altera roteamento e configurações de áudio.
- RECORD_AUDIO: Grava áudio ou habilita chamadas de voz/vídeo.
- CAMERA: Captura fotos/vídeos ou habilita câmera no WebRTC.
- CAPTURE_AUDIO_OUTPUT: Permissão protegida pelo sistema.
- VIBRATE: Controla o motor de vibração.
- ACCESS_NETWORK_STATE: Consulta a conectividade atual.
- ACCESS_WIFI_STATE: Consulta informações da conexão Wi-Fi.
- INTERNET: Permite abrir conexões de rede.
- WAKE_LOCK: Mantém CPU ativa durante operações definidas.
- READ_MEDIA_AUDIO: Acesso a arquivos de áudio compartilhados.
- READ_MEDIA_VIDEO: Acesso aos vídeos compartilhados.
- READ_MEDIA_IMAGES: Acesso às imagens compartilhadas no aparelho.
- READ_MEDIA_VISUAL_USER_SELECTED: Acesso parcial às imagens/vídeos escolhidos.
- MANAGE_MEDIA: Gerencia itens de mídia em situações autorizadas.
- MANAGE_EXTERNAL_STORAGE: Acesso amplo ao armazenamento; restrito na loja.
- READ_EXTERNAL_STORAGE: Permissão antiga, limitada por maxSdkVersion.
- WRITE_EXTERNAL_STORAGE: Permissão antiga, limitada por maxSdkVersion.
- REQUEST_INSTALL_PACKAGES: Acesso especial; distribuição sujeita a política.
- WRITE_CONTACTS: Cria ou modifica contatos.
- READ_BASIC_PHONE_STATE: Consulta estado básico da telefonia.
- CALL_PHONE: Inicia chamadas telefônicas.
- READ_PHONE_NUMBERS: Acesso ao número associado à linha.
- ANSWER_PHONE_CALLS: Permite atender chamadas recebidas.
- READ_CALL_LOG: Permissão restrita por política.
- WRITE_CALL_LOG: Permissão restrita por política.
- POST_NOTIFICATIONS: Solicita autorização para notificações no Android 13+.
- ACCESS_NOTIFICATION_POLICY: Acesso especial à política de notificações.
- BIND_NOTIFICATION_LISTENER_SERVICE: Serviço com ativação manual nas configurações.
- SYSTEM_ALERT_WINDOW: Autorizar exibição sobre outros apps.
- REQUEST_IGNORE_BATTERY_OPTIMIZATIONS: Solicita exceção para a otimização.
- USE_FULL_SCREEN_INTENT: Uso limitado principalmente a chamadas e alarmes.
- CAPTURE_VIDEO_OUTPUT: Permissão protegida do sistema.
- FOREGROUND_SERVICE_MICROPHONE: Captura contínua em caso permitido.
- FOREGROUND_SERVICE_CAMERA: Captura contínua em caso permitido.
- FOREGROUND_SERVICE_MEDIA_PROJECTION: Exige consentimento MediaProjection.
- FOREGROUND_SERVICE_PHONE_CALL: Integração de chamadas e elegibilidade.
- FOREGROUND_SERVICE_MEDIA_PROCESSING: Processamento demorado de mídia; limite de tempo.

Uma permissão declarada não é autorização concedida. Health Connect precisa da biblioteca/API Health Connect e do fluxo de autorização próprio; as permissões android.permission.health.* não são solicitadas pelo diálogo genérico desta base. Acessibilidade, VPN, leitor de notificações e administração do dispositivo exigem consentimento e implementação específica. Os componentes gerados são pontos de partida.

Tipos de serviço selecionados: microphone, phoneCall, camera, mediaProjection, mediaPlayback. Verifique elegibilidade, regras de tempo e início em segundo plano na documentação Android.
