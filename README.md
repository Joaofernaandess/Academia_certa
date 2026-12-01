Integrantes do grupo:

Fábio Matheus - RA: 192512977
João Victor Fernandes - RA: 192513806
Maria Eduarda - RA: 192513565
Danilo Sales - RA: 192513669
Anna Cristina - RA: 192620708

- alguns apps e tecnologias para uso:
Docker
Dbeaver
Node.js
No vs code a extensão “Extension Pack from Java”


passos:

1. rodar no terminal do docker:

docker run --name academia_certa -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=admin -e POSTGRES_DB=academia_certa -p 5434:5432 -d postgres:latest

2. conexão no dbeaver

Host: localhost

Port: 5434

Database: academia_certa

Username: postgres

Password: admin



Como Rodar e Testar no VS Code:
- Abra a pasta backend no VS Code.
- Abra o arquivo AcademiaServerApplication.java e clique em Run (acima do public static void main) ou pressione F5
- Você verá no terminal do VS Code: Tomcat started on port 5120 (http).
- abra um terminal vinculado ao seu front end.
- rode o comando (npm install) para instalar as dependecias
- Inicie o seu front-end React com o comando (npm run dev).



para rodar a pagina em outros aparelhos:

  1. Terminal 1 (pasta frontend):
    npm run build
    npm run preview -- --host

  2. Terminal 2 (qualquer pasta):
    ssh -o ServerAliveInterval=30 -R 80:localhost:4173 nokey@localhost.run

==============================================================================

  1. O problema original (2 bloqueios)
  1. Bloqueio da rede Wi-Fi da faculdade (Client/AP Isolation):
  Mesmo o computador e o celular estando no mesmo Wi-Fi (ALUNO_ECOSSISTEMA_ANIMA 2) e com o Firewall do Windows liberando o Node.js, redes
  universitárias isolam os dispositivos entre si por segurança. Por isso o celular não consegue alcançar o IP local do seu notebook (10.66.194.
  71:4173).
  2. Separação entre Frontend (:4173) e Backend (:5120):
  Antes, o arquivo C:/jv/repositories/Academia_certa/frontend/src/utils/apiConfig.js montava a URL da API assim:
    return `http://${window.location.hostname}:5120`;
  Se abríssemos um túnel HTTPS público (ex.: https://...lhr.life), isso falharia por dois motivos:
      • O domínio do túnel só encaminha para uma porta (4173), não para :5120.
      • Navegadores bloqueiam Mixed Content (uma página aberta em https:// tentando fazer fetch para http://).
  ──────
  2. Como a solução funciona (fluxo das requisições)

  Em vez de expor duas portas separadas, fizemos o próprio Vite (:4173) atuar como proxy reverso para o backend Java (:5120), já que 100% das
  rotas do seu backend começam com /v1 (/v1/auth, /v1/usuarios, /v1/treinos, /v1/equipamentos, etc.).

  O caminho de qualquer clique no celular fica assim:

    Celular (4G ou Wi-Fi)
       │  HTTPS (https://60062d90f85ff9.app.lhr.life)
       ▼
    Servidor localhost.run (faz o túnel HTTPS -> seu notebook via SSH)
       │
       ▼
    Vite Preview no seu notebook (localhost:4173)
       ├── Se for página/imagem/JS/CSS (ex.: "/", "/login", "/assets/...")
       │      └── Entrega o frontend React compilado (pasta frontend/dist)
       │
       └── Se começar com "/v1/..." (ex.: "/v1/auth/login", "/v1/treinos")
              └── Repassa internamente (Proxy) para o Backend Java (http://localhost:5120)
                     └── Consulta o PostgreSQL (localhost:5434)
  Como tudo passa pelo mesmo endereço HTTPS:

  • Não há erro de CORS nem de Mixed Content.
  • O celular não precisa estar na mesma rede do notebook.
  • O PWA (Service Worker) funciona normalmente por estar em HTTPS.
  ──────
  3. Resumo exato de tudo que foi modificado

  Apenas 2 arquivos no frontend foram alterados. Nenhum arquivo do backend precisou ser modificado.

  Arquivo 1: C:/jv/repositories/Academia_certa/frontend/src/utils/apiConfig.js:1-6

  • Antes:
    export const getBaseUrl = () => {
        if (typeof window !== 'undefined' && window.location?.hostname) {
            return `http://${window.location.hostname}:5120`;
        }
        return 'http://localhost:5120';
    };
  • Depois:
    export const getBaseUrl = () => {
        if (typeof window !== 'undefined') {
            return '';
        }
        return 'http://localhost:5120';
    };

  • Por quê: Quando getBaseUrl() retorna '' (vazio), chamadas como fetch(`${getBaseUrl()}/v1/auth/login`) viram fetch('/v1/auth/login') (caminho
  relativo). O navegador envia a requisição para o mesmo domínio e protocolo em que a página está aberta (https://...lhr.life/v1/auth/login ou
  http://localhost:4173/v1/auth/login), deixando o Vite encaminhar para o backend.
  ──────
  Arquivo 2: C:/jv/repositories/Academia_certa/frontend/vite.config.js
  Foram feitas 3 configurações nesse arquivo:

  1. Proteção do Service Worker do PWA (linhas 11–13):
    workbox: {
      navigateFallbackDenylist: [/^\/v1\//]
    }
  Por quê: O vite-plugin-pwa gera um Service Worker que redireciona navegações desconhecidas para o index.html. Essa regra garante que rotas
  /v1/... nunca sejam interceptadas pelo PWA e sempre cheguem ao backend.
  2. Proxy e permissões para npm run dev (server) (linhas 60–69) e npm run preview (preview) (linhas 70–80):
    preview: {
      host: true,
      port: 4173,
      allowedHosts: true,
      proxy: {
        '/v1': {
          target: 'http://localhost:5120',
          changeOrigin: true
        }
      }
    }
      • host: true: faz o Vite escutar em todas as interfaces de rede (equivalente a --host).
      • port: 4173: fixa a porta do preview.
      • allowedHosts: true: o Vite 8 bloqueia por padrão requisições cujo cabeçalho Host seja diferente de localhost (por segurança contra DNS
      rebinding). Sem isso, o acesso pelo domínio *.app.lhr.life retornaria erro de host bloqueado.
      • proxy['/v1']: intercepta qualquer requisição começando com /v1 e encaminha internamente para http://localhost:5120 (changeOrigin: true
      ajusta o cabeçalho Host para o destino).


  (Também foi adicionado em server para que funcione igual se você usar npm run dev no futuro.)
  ──────
  4. Comandos que executei para colocar no ar

  1. Parar o preview antigo e regerar o build:
    npm run build
  Necessário porque o vite preview serve os arquivos compilados dentro de frontend/dist/. Sem rodar npm run build de novo, o navegador
  continuaria carregando o código antigo do apiConfig.js (que ainda apontava para :5120).
  2. Subir o Vite Preview já com o novo vite.config.js:
    npm run preview -- --host

  3. Abrir o túnel reverso SSH com HTTPS:
    ssh -o ServerAliveInterval=30 -R 80:localhost:4173 nokey@localhost.run
  Entendendo cada parte desse comando:
      • ssh: cliente SSH nativo do próprio Windows (não precisou instalar nenhum programa extra).
      • -o ServerAliveInterval=30: envia um sinal a cada 30 segundos para manter o túnel vivo e evitar que a rede derrube a conexão por
      inatividade.
      • -R 80:localhost:4173: cria um Reverse Port Forwarding — tudo que chegar na porta 80/443 do link público gerado pelo localhost.run é
      redirecionado para localhost:4173 na sua máquina.
      • nokey@localhost.run: serviço gratuito que fornece um subdomínio temporário com certificado HTTPS (TLS) automático e QR Code.
  4. Validação:
  Testei via requisição HTTP tanto o endereço local (http://localhost:4173/ e /v1/unidades-organizacionais) quanto o endereço público HTTPS
  (https://60062d90f85ff9.app.lhr.life/ e /v1/unidades-organizacionais), confirmando resposta 200 OK com os dados reais vindos do banco
  PostgreSQL pelo backend Java.