# Pacote Pages independente do HF — 22/12/2026 (tarde)

Preparado sem mexer no repo local, no zip anterior, no HF e sem publicar nada.

- index.html: 191 referências de imagem que apontavam para o endereço
  estático do Hugging Face trocadas por caminho relativo (./assets/...).
- Conferência: 189 imagens únicas referenciadas, 0 faltando na pasta assets
  (393 arquivos de imagem no total, igual ao pacote versionado).
- A API do jogo continua apontando para o servidor da API (3 referências),
  como deve ser: só as imagens deixaram de depender do HF.
- Teste local: index e imagens de amostra responderam 200 servidos da pasta.
- rollback-nivel21/ incluído sem alteração.

Uso: quando o repositório gianfnaves/uid000-tap-game existir, subir o
conteúdo DESTE pacote (index.html + assets/ + rollback-nivel21/), ativar
Pages main/raiz e provar abrir+funcionar nível 21/Boost 12 no aparelho
antes de trocar o BotFather ou aposentar o HF. Prova no aparelho ainda
não feita — não declarar resolvido sem ela.
