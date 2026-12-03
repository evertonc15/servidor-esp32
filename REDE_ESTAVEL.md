# IP da ESP por DHCP e descoberta do Flask

A ESP pede um endereço livre ao roteador por DHCP. Isso evita disputar `192.168.2.5` com outro aparelho da rede. O notebook também usa DHCP. O Flask anuncia seu endereço por mDNS como `servidor-esp32.local`, na porta 5050, e acompanha mudanças de IP a cada 10 segundos. A ESP confirma `/identidade` antes de enviar dados ou registrar seu endereço em `/meuip?ip_fixo=0`.

O Flask também procura o serviço mDNS `esp32c3vent._http._tcp.local.` anunciado pela ESP e chama `GET /servidor` no IP encontrado. Depois do primeiro registro, o IP DHCP recente no banco pode servir como alternativa se a busca mDNS falhar. Esse aviso não consulta sensores nem aciona relés. `ESP_FIXED_IP` deve ficar vazio no modo DHCP: enviar avisos a `.5` atingiria o outro equipamento que usa esse endereço.

## Aplicar a atualização

1. Pause o automático no painel atual. Deixe ventilador e umidificador fisicamente desligados.
2. Encerre o Flask antigo com Ctrl+C. Na pasta `servidor-esp32`, instale as dependências caso ainda não tenham sido instaladas:

   ```powershell
   & ".\.venv\Scripts\python.exe" -m pip install -r requirements.txt
   ```

3. Abra `../codigoEsp32/codigoEsp32.ino` no Arduino IDE, selecione ESP32 Dev Module e a porta conectada, clique em Verificar e depois Enviar. O Wi-Fi existente, os pinos e os pulsos foram preservados. ESPmDNS acompanha o pacote ESP32; DHT e suas dependências continuam necessárias.
4. Deixe `ESP_FIXED_IP` ausente ou vazio no `.env`, inicie o Flask por `iniciar.cmd` ou pelo comando abaixo e mantenha notebook e ESP na mesma rede de casa:

   ```powershell
   & ".\.venv\Scripts\python.exe" app.py
   ```

O firmware informa `ip_fixo=0` no registro. O IP atribuído aparece no Monitor Serial e em `/placas` após o registro. O banco preserva leituras e decisões anteriores.

## Conferir sem acionar relés

Abra [estado da rede](http://localhost:5050/rede/status). Espere `ativo: true`, `porta: 5050` e `enderecos` com o IP atual do notebook. Em [placas](http://localhost:5050/placas), após o registro, a ESP deve aparecer com o IP DHCP mostrado no Serial e `ip_fixo: false`.

No Monitor Serial a 115200 baud, espere (a descoberta pode ser por mDNS ou aviso HTTP):

```text
Wi-Fi conectado! IP por DHCP: http://<IP-ATRIBUIDO-A-ESP>
Servidor Flask encontrado automaticamente: http://<IP-atual-do-notebook>:5050
HTTP GET http://<IP-atual-do-notebook>:5050/meuip?...ip_fixo=0 | codigo=200
```

Com o aviso direto, o Serial mostra `Servidor Flask confirmado` após a verificação de `/identidade`. Em `/rede/status`, `aviso_http.ip_esp` mostra o IP DHCP encontrado e `aceito: true` indica que a ESP recebeu o aviso. O primeiro encontro precisa funcionar por mDNS em pelo menos um dos sentidos; depois do registro, o Flask também pode avisar o IP DHCP recente.

Consulte `http://<IP-ATRIBUIDO-A-ESP>/temperatura`, `/nivel` e `/diagnostico` usando o IP mostrado no Serial. A API de nível normaliza a leitura: `1` significa com água e `0` significa sem água. A ligação física permanece LOW = com água.

No [painel](http://localhost:5050/agente), confirme ambos desligados e só então ative o automático. Uma leitura chega a cada dois minutos. Após usar botões físicos, comandos diretos na ESP ou reiniciar a placa, pause e sincronize novamente os estados observados.

## Quando o notebook mudar de endereço

O anúncio será atualizado; a ESP abandona o endereço antigo quando a identificação ou o envio falhar e volta a procurar o servidor. Aguarde alguns ciclos de descoberta e registro, pois caches mDNS podem atrasar a troca. Não precisa regravar o Arduino só porque o notebook mudou de IP dentro de `192.168.2.0/24`.

Se `/rede/status` indicar que não há IPv4 na rede configurada, confira a conexão Wi-Fi do notebook. `DISCOVERY_NETWORK` no `.env` permite selecionar a rede anunciada. O firmware verifica a sub-rede real recebida por DHCP, sem endereço, gateway ou máscara fixos.

Se o anúncio estiver ativo, mas a ESP não descobrir o Flask, confira `aviso_http` em `/rede/status`. A primeira descoberta depende de mDNS entre notebook e ESP. Após o primeiro registro, o aviso direto pode usar o IP DHCP recente do banco. Se `/identidade` falhar, teste `http://<IP-do-notebook>:5050/identidade` em outro dispositivo no mesmo Wi-Fi. O Firewall do Windows deve permitir HTTP TCP 5050 na rede local. Não desative o firewall inteiro.

`ESP_FIXED_IP` deve ficar vazio no `.env` com o firmware DHCP. Só informe um valor para um firmware antigo que usa IP estático e exclusivo. O IP variável do notebook não precisa ser cadastrado no `.env` nem no firmware.

## Conflito de IP que motivou a mudança

Em 27/11/2026, `192.168.2.5` respondeu ao ping com a ESP desconectada. O notebook associou esse IP ao MAC `7a-5c-7f-9d-35-f7`, diferente do MAC da ESP (`20-50-0d-cd-e1-ec`). DHCP permite que o roteador escolha um endereço livre sem exigir acesso à sua configuração. Depois do upload, confirme no `arp -a` do notebook que o novo IP da ESP corresponde ao seu MAC.

## Verificações desta atualização

A suíte usa transporte simulado e não pulsa os relés. Os testes PostgreSQL usam schemas temporários. Os testes de descoberta cobrem o novo IP DHCP via mDNS e o IP recente do banco. O sketch compilou no Arduino IDE com a placa ESP32 Dev Module. A verificação após enviar o firmware à placa real ainda é necessária.

Referências: [Wi-Fi da Espressif](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/wifi.html), [API python-zeroconf](https://python-zeroconf.readthedocs.io/en/latest/api.html).
