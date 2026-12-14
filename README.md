# Workout — Controle de Hipertrofia e Sobrecarga Progressiva

Aplicação web multiplataforma (PWA) voltada para o planejamento, execução e acompanhamento de treinos de musculação com foco em hipertrofia e sobrecarga progressiva, oferecendo persistência local e sincronização em nuvem via Supabase.

## Captura de Tela

![Tela inicial do Workout exibindo o resumo semanal e o treino do dia](docs/preview.png)

## Funcionalidades

- **Dashboard e Calendário Semanal**: Visualização dos sete dias da semana com destaque para o dia atual, indicação de rotinas programadas e acesso rápido ao treino do dia.
- **Gerenciador de Rotinas**: Criação e edição de treinos (A, B, C, etc.) com definição de tempo de descanso padrão e categorização detalhada de séries (Aquecimento, Feeder Set, Work Set, Top Set, Back Off e Rest Pause), permitindo adicionar, remover e reordenar séries.
- **Modo de Execução (Live Workout)**: Fluxo sequencial por exercício exibindo o último desempenho registrado e o recorde pessoal (PR) de cada série, além de cronômetro de descanso regressivo com alertas sonoros sintetizados via Web Audio API.
- **Histórico e Análise de Evolução**: Registro cronológico das sessões concluídas com duração total, volume levantado e gráfico vetorial (SVG) de evolução de carga por exercício, além de exportação e importação de backup em JSON.
- **PWA e Sincronização**: Suporte a instalação como aplicativo (Web App Manifest e Service Worker) com cache offline e autenticação/sincronização na nuvem via Supabase.

## Estrutura de Arquivos

| Caminho | Descrição |
| :--- | :--- |
| `index.html` | Documento principal da aplicação, contendo a barra de navegação superior, o contêiner dinâmico e a barra de abas inferior para dispositivos móveis. |
| `css/styles.css` | Folha de estilos principal com tema escuro, layout responsivo e componentes de interface inspirados no padrão iOS/macOS. |
| `js/app.js` | Orquestrador da aplicação; inicializa telas, gerencia navegação, eventos globais de sincronização e estado de autenticação. |
| `js/models.js` | Modelos de dados e estruturas padrão para rotinas, exercícios, séries e registros de treino. |
| `js/components/icons.js` | Biblioteca de ícones vetoriais (SVG) reutilizáveis na interface. |
| `js/screens/dashboard.js` | Tela inicial com calendário semanal, resumo do treino programado e atalho para iniciar a sessão. |
| `js/screens/routineManager.js` | Tela de criação, edição e organização das rotinas e séries de treino. |
| `js/screens/liveWorkout.js` | Tela de execução do treino em tempo real, controle de cargas/repetições, cronômetro e finalização da sessão. |
| `js/screens/history.js` | Tela de histórico de treinos, visualização de detalhes da sessão, gráfico de evolução e backup JSON. |
| `js/services/storageService.js` | Camada de persistência local (`localStorage` / cache) e sincronização de rotinas, histórico e treino ativo. |
| `js/services/supabaseClient.js` | Integração com o Supabase para autenticação de usuários e sincronização de dados na nuvem. |
| `js/services/benchmarkService.js` | Cálculo e consulta do último desempenho e do recorde pessoal (PR) por exercício e tipo de série. |
| `js/services/timerService.js` | Gerenciamento do cronômetro regressivo de descanso entre séries. |
| `js/services/audioService.js` | Síntese de alertas sonoros de contagem regressiva e término de descanso utilizando a Web Audio API. |
| `manifest.json` | Manifesto PWA com metadados, ícones e configuração de exibição standalone. |
| `sw.js` | Service Worker responsável pelo cache de arquivos estáticos para funcionamento offline. |
| `server.js` | Servidor HTTP simples em Node.js para servir a aplicação localmente. |
| `build-env.js` | Script de build para injeção de variáveis de ambiente do Supabase nos arquivos de saída (`public/` e `dist/`). |
| `package.json` | Metadados do projeto e script de build (`npm run build`). |
| `.env.example` | Exemplo das variáveis de ambiente necessárias (`VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY`). |

## Tecnologias Utilizadas

- HTML5 e CSS3
- JavaScript (ES6 Modules)
- Web Audio API e Service Workers (PWA)
- Supabase (autenticação e banco de dados em nuvem)
- Node.js (servidor local e script de build)

## Como Executar

### Via Node.js

```bash
node server.js
```

Em seguida, acesse o endereço exibido no terminal pelo navegador.

### Via Servidor HTTP Estático

Caso prefira servir os arquivos diretamente com Python:

```bash
python -m http.server 8080
```

Acesse `http://localhost:8080` no navegador. Para habilitar a sincronização em nuvem, configure o arquivo `.env` com base no `.env.example` e execute `npm run build`.
