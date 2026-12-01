
# Diagrama Entidade-Relacionamento (DER) — Lumiê

Este diagrama representa uma proposta de modelo lógico relacional para a plataforma Lumiê. As entidades contemplam usuários, estudantes, profissionais, missões, sessões de foco, dificuldades de estudo e estratégias compartilhadas.

```mermaid
erDiagram
    PERFIS_ACESSO ||--o{ USUARIOS : define
    USUARIOS ||--o| ESTUDANTES : possui
    USUARIOS ||--o| PROFISSIONAIS : possui
    USUARIOS ||--o{ REGISTROS_DIFICULDADES : informa
    CATEGORIAS_DIFICULDADES ||--o{ REGISTROS_DIFICULDADES : classifica

    CATEGORIAS_MISSOES ||--o{ MISSOES : organiza
    MISSOES ||--o{ ESTUDANTE_MISSOES : compoe
    ESTUDANTES ||--o{ ESTUDANTE_MISSOES : realiza
    ESTUDANTES ||--o{ SESSOES_FOCO : registra
    ESTUDANTES ||--o{ REFLEXOES : escreve
    ESTUDANTES ||--o{ METAS_ESTUDO : define
    METAS_ESTUDO ||--o{ PROGRESSO_METAS : acompanha

    CATEGORIAS_ESTRATEGIAS ||--o{ ESTRATEGIAS : classifica
    ESTRATEGIAS ||--o{ PUBLICACOES_ESTRATEGIAS : possui
    PROFISSIONAIS ||--o{ PUBLICACOES_ESTRATEGIAS : publica
    ESTUDANTES ||--o{ FAVORITOS_ESTRATEGIAS : salva
    ESTRATEGIAS ||--o{ FAVORITOS_ESTRATEGIAS : recebe
    ESTUDANTES ||--o{ FEEDBACK_ESTRATEGIAS : envia
    ESTRATEGIAS ||--o{ FEEDBACK_ESTRATEGIAS : recebe

    USUARIOS ||--o{ NOTIFICACOES : recebe
    USUARIOS ||--o| PREFERENCIAS_USUARIO : configura

    PERFIS_ACESSO {
        int id_perfil PK
        string nome
        string descricao
    }

    USUARIOS {
        int id_usuario PK
        int id_perfil FK
        string nome
        string email
        string uid_firebase
        date data_cadastro
        boolean ativo
    }

    ESTUDANTES {
        int id_estudante PK
        int id_usuario FK
        string curso
        int periodo
    }

    PROFISSIONAIS {
        int id_profissional PK
        int id_usuario FK
        string registro_profissional
        string especialidade
    }

    CATEGORIAS_DIFICULDADES {
        int id_categoria_dificuldade PK
        string nome
        string descricao
    }

    REGISTROS_DIFICULDADES {
        int id_registro PK
        int id_estudante FK
        int id_categoria_dificuldade FK
        date data_registro
        string observacao
    }

    CATEGORIAS_MISSOES {
        int id_categoria_missao PK
        string nome
        string descricao
    }

    MISSOES {
        int id_missao PK
        int id_categoria_missao FK
        string titulo
        string descricao
        int duracao_estimada
    }

    ESTUDANTE_MISSOES {
        int id_estudante_missao PK
        int id_estudante FK
        int id_missao FK
        string status
        date data_inicio
        date data_conclusao
    }

    SESSOES_FOCO {
        int id_sessao PK
        int id_estudante FK
        string atividade
        int duracao_minutos
        datetime inicio
        datetime fim
    }

    REFLEXOES {
        int id_reflexao PK
        int id_estudante FK
        string texto
        datetime data_criacao
    }

    METAS_ESTUDO {
        int id_meta PK
        int id_estudante FK
        string titulo
        string descricao
        date prazo
        string status
    }

    PROGRESSO_METAS {
        int id_progresso PK
        int id_meta FK
        date data_atualizacao
        int percentual
        string observacao
    }

    CATEGORIAS_ESTRATEGIAS {
        int id_categoria_estrategia PK
        string nome
        string descricao
    }

    ESTRATEGIAS {
        int id_estrategia PK
        int id_categoria_estrategia FK
        string titulo
        string descricao
        string tipo_conteudo
        datetime data_criacao
    }

    PUBLICACOES_ESTRATEGIAS {
        int id_publicacao PK
        int id_profissional FK
        int id_estrategia FK
        datetime data_publicacao
    }

    FAVORITOS_ESTRATEGIAS {
        int id_favorito PK
        int id_estudante FK
        int id_estrategia FK
        datetime data_salvamento
    }

    FEEDBACK_ESTRATEGIAS {
        int id_feedback PK
        int id_estudante FK
        int id_estrategia FK
        int avaliacao
        string comentario
        datetime data_feedback
    }

    NOTIFICACOES {
        int id_notificacao PK
        int id_usuario FK
        string titulo
        string mensagem
        datetime data_envio
        boolean visualizada
    }

    PREFERENCIAS_USUARIO {
        int id_preferencia PK
        int id_usuario FK
        string tema
        boolean notificacoes_ativas
        string preferencias_estudo
    }
```
