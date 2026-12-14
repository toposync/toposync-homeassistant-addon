# Toposync Remote Instance — Instância remota

[English setup](https://github.com/toposync/toposync-homeassistant-addon/blob/main/toposync_proxy/DOCS.md)

Este complemento instala **somente o acesso a uma instância Toposync já instalada em outro lugar**. Processamento, câmeras, arquivos e atualizações permanecem nessa instância. Não é necessário instalar **Toposync Full Application** junto dele. “Remota” também inclui outra máquina virtual no mesmo computador físico.

Para instalar a aplicação completa dentro do Home Assistant, escolha **Toposync Full Application** na mesma loja.

## 1. Prepare a instância remota

Use o Toposync **0.10.0 ou mais recente**, que implementa o acesso autenticado em `/api/auth/ingress-proxy`. O complemento verifica esse suporte antes de encaminhar as requisições. Uma versão publicada antiga com o mesmo número não garante compatibilidade.

Antes de ativar a autenticação híbrida, acesse o Toposync diretamente por uma conexão protegida e crie uma conta local proprietária. Ela permite recuperar o acesso quando o Home Assistant estiver indisponível. A criação inicial da conta pelo acesso direto fica desativada no modo híbrido.

Gere uma credencial dedicada em um computador confiável:

```bash
python3 -c 'import secrets; print(secrets.token_urlsafe(48))'
```

Trate o resultado como uma senha. Configure o processo ou contêiner remoto:

```yaml
environment:
  TOPOSYNC_AUTH_MODE: home_assistant_hybrid
  TOPOSYNC_AUTH_INGRESS_PROXY_TOKEN: "${TOPOSYNC_INGRESS_PROXY_TOKEN}"
  TOPOSYNC_AUTH_INGRESS_TRUSTED_IPS: "${TOPOSYNC_INGRESS_PROXY_SOURCE}"
  TOPOSYNC_STREAMING_HLS_PUBLIC_MODE: proxy
  FORWARDED_ALLOW_IPS: ""
```

Preencha `TOPOSYNC_INGRESS_PROXY_TOKEN` com a credencial gerada. Preencha `TOPOSYNC_INGRESS_PROXY_SOURCE` com o endereço de origem efetivamente visto pelo Toposync: pode ser o Home Assistant, a passagem de rede do Docker ou outro proxy HTTPS. Use somente os endereços necessários, separados por vírgulas; `*` é rejeitado. A credencial continua obrigatória mesmo quando vários clientes compartilham esse endereço.

`FORWARDED_ALLOW_IPS: ""` mantém o endereço real da conexão na verificação. Se houver outro proxy HTTPS antes do Toposync, ele deve encaminhar o domínio configurado para o servidor correto e preservar `X-Forwarded-Host`, `X-Forwarded-Proto`, `X-Ingress-Path`, `X-Toposync-Ingress-Token` e os três cabeçalhos `X-Remote-User-Id`, `X-Remote-User-Name` e `X-Remote-User-Display-Name`. Restrinja os pontos de acesso e não registre credenciais ou endereços de mídia assinados nos logs.

## 2. Instale e configure o complemento

Adicione `https://github.com/toposync/toposync-homeassistant-addon` aos repositórios da loja, instale **Toposync Remote Instance** e abra **Configuração**.

| Campo | O que preencher |
| --- | --- |
| **Endereço da instância remota** (`server_url`) | Obrigatório. Exemplo: `https://toposync.example.com:8443`. Use somente a origem, sem usuário, senha, caminho, parâmetros ou fragmento. O Toposync precisa estar servido em `/`. |
| **Credencial de acesso à instância remota** (`proxy_token`) | Obrigatório. A mesma credencial de `TOPOSYNC_AUTH_INGRESS_PROXY_TOKEN`, com 32–256 letras, números, sublinhados ou hífens. Não use o token do Home Assistant. |
| **Certificado de confiança local** (`trusted_certificate`) | Opcional. Nome do arquivo PEM público, como `local-ca.pem`, na pasta dedicada deste complemento. Vazio usa somente autoridades do sistema. |
| **Permitir HTTP por túnel privado criptografado** (`allow_http`) | Deixe desativado para exigir HTTPS válido. Ative somente quando um túnel privado existente proteger toda a conexão. Uma rede local comum não criptografa a credencial. |

Os dois campos obrigatórios começam vazios porque dependem da sua instalação. O endereço precisa ser acessível **a partir do complemento**. `localhost` aponta para o próprio contêiner, mesmo que as máquinas virtuais estejam no mesmo servidor físico.

O HTTPS verifica cadeia, validade e nome do servidor. As autoridades do sistema continuam confiáveis quando um certificado local é configurado. Não há opção para desativar essa verificação.

Salve, inicie o complemento e selecione **Abrir interface web**. Ative **Mostrar na barra lateral** se desejar. A entrada será **Toposync Remote**. Os nomes da loja e da barra lateral permanecem em inglês; os campos acompanham o idioma do Home Assistant, e os erros de conexão acompanham o idioma principal do navegador. Há traduções em inglês e português brasileiro.

Não é necessário publicar portas. O acesso é restrito a administradores do Home Assistant; eles recebem o papel proprietário (`owner`) no Toposync por padrão. Não há mapeamento individual de permissões nesta versão. O acesso direto ao Toposync continua usando as contas locais.

### Certificados locais sem imagem personalizada

A conexão do navegador com o Home Assistant e a conexão do complemento com o Toposync são conexões TLS distintas. A confiança do navegador não é transferida ao complemento. O nome HTTPS remoto deve resolver dentro do contêiner e corresponder ao nome alternativo do certificado; não é necessário um domínio público.

1. Obtenha, por um canal confiável, o certificado público da autoridade local ou o certificado público autoassinado do servidor. Confira sua impressão digital por um canal independente. Nunca copie uma chave privada nem confie automaticamente no certificado recebido por uma conexão não verificada.
2. Use uma ferramenta de arquivos existente que exponha as pastas de configuração dos aplicativos. Coloque `local-ca.pem` na pasta deste complemento em `/app_configs/<identificador-instalado>/` (instalações anteriores expõem `/addon_configs/<identificador-instalado>/`). Use o identificador mostrado pelo Home Assistant, incluindo o prefixo do repositório. Essa pasta é montada somente para leitura em `/config` dentro do proxy; não é a pasta principal do Home Assistant.
3. Configure **Certificado de confiança local** como `local-ca.pem`, salve e reinicie. Somente nomes de arquivo são aceitos, sem caminhos absolutos, subdiretórios ou links simbólicos. O arquivo deve conter apenas certificados PEM públicos, com até 1 MiB. Vários certificados são permitidos para uma transição deliberada de confiança.
4. Abra o painel. Preserve a credencial dedicada, a origem permitida e a identidade do Home Assistant: confiar no certificado não concede acesso à aplicação.

A montagem dedicada exige suporte do Supervisor à configuração pública de complementos, introduzido em novembro de 2023. O manifesto usa `addon_config`, também aceito pelo Supervisor atual como nome anterior de `app_config`. Não monta as pastas de outros aplicativos nem a configuração do Home Assistant. Consulte a [configuração oficial](https://contributors.home-assistant.io/apps/reference/configuration/#folders) e a [introdução da pasta dedicada](https://developers.home-assistant.io/blog/2023/11/06/public-addon-config/).

A cada inicialização, o complemento valida o arquivo e prepara `/run/nginx/trusted-certificates.pem` com as autoridades do sistema e os certificados públicos configurados. A configuração fica fora da imagem e sobrevive à sua atualização, sem recompilação personalizada. O Nginx mantém a [verificação TLS do servidor](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_ssl_trusted_certificate).

Na renovação pela mesma autoridade, atualize normalmente o certificado e a cadeia completa do servidor. Ao trocar de autoridade ou renovar um certificado autoassinado, atualize também o PEM por canal confiável e reinicie o complemento. Durante uma transição planejada, o PEM pode conter as duas autoridades públicas; remova a antiga depois da troca e reinicie novamente. Certificados expirados e nomes incorretos continuam rejeitados.

Um arquivo inválido impede a inicialização e produz erro `trusted_certificate`. Corrija ou restaure o arquivo e reinicie. Esvaziar a opção restaura somente as autoridades do sistema; isso funciona apenas se elas já confiarem no servidor. Preserve o acesso local direto ao Toposync para recuperação, sem desativar TLS. Inclua a pasta dedicada no backup do complemento e confira o arquivo após restaurar.

### Migração da cópia local para a loja

Confira primeiro se a versão da loja oferece `trusted_certificate`. A versão oficial 0.15.0 ainda não oferece esse campo. Preserve o acesso direto do proprietário e faça cópias do aplicativo local, das opções e do servidor remoto separadamente. Instale o item do repositório como outro aplicativo e use a pasta de configuração **dele**. Copie somente o certificado público em formato PEM com nome terminado em `.pem`. Verifique a impressão SHA-256 por canal independente. Informe a credencial dedicada em ambiente privado. Para um endereço IP, o certificado testado inclui entradas IP e DNS para o mesmo endereço. Prefira um nome DNS resolvível que conste no certificado. Uma origem HTTP não aceita esse campo.

Pare o proxy local antes de iniciar o da loja. Teste o painel após reiniciar, atualize os favoritos e confira a origem do aplicativo na loja. Se o acesso falhar, pare o novo proxy e reinicie o anterior com suas configurações originais. Preserve a cópia local até validar o acesso e a recuperação.

## 3. Arquivos, vídeo e operação

Interface, arquivos, consultas, transmissões HLS, eventos contínuos e WebSockets passam pelo complemento. Uploads têm limite de 1 GiB; conexões de transmissão têm limite de uma hora sem atividade. Use HLS dentro do Home Assistant. RTSP e o transporte de mídia WebRTC exigem configuração de rede própria.

Parar, atualizar ou desinstalar este complemento não para o processamento remoto nem apaga seus dados. O backup do Home Assistant inclui as opções e a credencial do complemento, mas **não os dados remotos**. Proteja o backup e faça uma cópia independente dos dados da instância.

A extensão Home Assistant do Toposync requer seu próprio endereço e credencial de API. Este complemento não exporta a credencial do Supervisor nem configura entidades, GPU, Samba ou servidores de mídia.

## Se não conectar

- **Acesso negado:** confira se as duas credenciais coincidem, se o endereço de origem está permitido e se o usuário atual é administrador. Entre novamente no Home Assistant e reabra o painel.
- **Conexão indisponível:** confira o endereço, a rede, a resolução do nome, o certificado e o suporte ao proxy autenticado no servidor. Corrija e recarregue a página.
- **Erro na inicialização:** o log indica o campo inválido e o formato esperado. Corrija em Configuração, salve e reinicie. As mensagens não mostram os valores das opções.

O complemento se recupera quando o servidor volta, sem precisar reiniciar. A resolução de nomes é renovada após 30 segundos. A verificação de saúde observa somente o proxy local, evitando reinícios repetidos quando o servidor está desligado. Logs de requisições e erros do Nginx ficam desativados para não expor credenciais ou endereços assinados.

Para trocar a credencial, altere o valor na instância remota e no complemento e reinicie os serviços afetados. O painel fica indisponível enquanto os valores forem diferentes; o acesso direto continua disponível.
