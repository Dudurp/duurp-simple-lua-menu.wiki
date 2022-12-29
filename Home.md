local netConnect =  requer ( ' coro-net ' ). conectar
local createServer =  requer ( ' coro-net ' ). criarservidor
local httpCodec =  requer ( ' http-codec ' )
local websocketCodec =  require ( ' websocket-codec ' )
wrapper local =  requer ( ' coro-wrapper ' )
local readWrap, writeWrap = wrapper. leitor , invólucro. escritor
local tlsWrap =  require ( ' coro-tls ' ). enrolar
divisão local =  requer ( ' coro-split ' )


 função  local connectRemote ( url , timeout )
  protocolo local , host, porta, caminho =  string.match (url, " ^(wss?)://([^:/]+):?(%d*)(/?[^#]*) " )
  tls local
  se protocolo ==  " ws "  então
    porta =  tonumber (porta) ou  80
    tls =  falso
  elseif protocolo ==  " wss "  então
    porta =  tonumber (porta) ou  443
    tls =  verdadeiro
  outro
    error ( " Desculpe, apenas os protocolos ws:// ou wss:// são suportados " )
  fim
  if  # caminho ==  0  então caminho =  " / "  fim

  local rawRead, rawWrite, socket =  assert ( netConnect ({host = host, porta = porta}, tempo limite))
  se é então
    rawRead, rawWrite =  tlsWrap (rawRead, rawWrite)
  fim
  leitura local , updateDecoder =  readWrap (rawRead, httpCodec. decoder ())
  gravação local , updateEncoder =  writeWrap (rawWrite, httpCodec. encoder ())

  -- Executa o handshake do websocket
  assert (websocketCodec. handshake ({
    hospedeiro = hospedeiro,
    caminho = caminho,
    protocolo =  " aceso "
  }, função ( req )
    escreva (pedido)
    local res =  ler ()
    se  não res , então  erro ( " Resposta do servidor ausente " ) end
    se res. código  ==  400  então
      p { req = req, res = res }
      razão local =  read () ou res. razão
      error ( " Solicitação inválida: "  .. motivo)
    fim
    res de retorno
  fim ))

  -- Atualize o protocolo para websocket
  updateDecoder (websocketCodec. decode )
  updateEncoder (websocketCodec. encode )

  retornar leitura, gravação, soquete
fim

createServer ( 4000 , função ( leitura , gravação , soquete )
  local webRead, webWrite, webSocket =  connectRemote ( " ws://myserver " )
  dividir ( função ()
    para pedaço em read do
      WebWrite ({
        corpo = pedaço
      })
    fim
    WebWrite ()
  fim , função ()
    para pedaço em webRead do
      escrever (pedaço. corpo )
    fim
    escrever ()
  fim )

fim )
