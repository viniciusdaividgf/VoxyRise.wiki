aa12:

  item:
    # Faz com que a arma seja identificada exclusivamente pelo tipo base  do item (Material), ignorando qualquer
    # metadado adicional que o Minecraft possa aplicar ao ItemStack — como durability, data value do item
    #
    # Isso garante que, mesmo que o item sofra alterações durante o jogo  (desgaste natural, modificações de
    # plugins, aplicação automática de  NBT ou ajustes visuais), ele continuará sendo reconhecido de forma
    # consistente como esta arma.
    #
    # Recomendado para armas que utilizam modelos customizados, texturas via resource pack ou qualquer sistema 
    # em que o  reconhecimento do item não deve depender de metadados variáveis.
    ignore_itemdata: true

    # Material base do item que representa a arma no inventário.
    type: iron_hoe

    # Nome exibido no título do item (display name).
    name: "&7Level.5 &bAA-12"

    # Descrição (lore) exibida ao passar o mouse sobre o item.
    lore:
      - "&8&lEscopeta nível 10"
      - ''
      - '&7O rifle de precisão &lMauser Srg'
      - '&7&lDesert &7é uma variante da sniper'
      - '&7AW Magnum, possuí uma camuflagem'
      - '&7desértica  é um cano  ligeraimente'
      - '&7um  pouco mais largo para causar'
      - '&7mais dano.'
      - ''
      - '&f&lEstatísticas'
      - '&9Dano:'
      - '&9Tempo de recarga:  3.8s'
      - '&9Taxa de disparo: 30'
      - '&9Dispersão: 0'
      - '&9Recoil: 15'
      - ''
      - ''

  gun:
    # Símbolo/ícone usado em menus ou interfaces e kill fedds.
    icon: "䠚䠛"

    # Tipo da arma SLOT (ex.: PISTOL, RIFLE, SHOTGUN, SNIPER...)
    # Usado pelo plugin para aplicar regras específicas.
    type: "SHOTGUN"

    # Texto exibido ao mostrar a arma (por exemplo na ACTION BARs).
    # As tags @ammo e @clip podem ser substituídas por valores atuais.
    display: "&bAA-12  <@ammp : @clip>"

    # Nome técnico/amigável da arma para logs, debug ou mensagens internas.
    display_name: "AA-12"

    # Pequena biografia / descrição adicional mostrada em menus ou interfaces.
    biography:
      - ''
      - ''

    # Tipo / ID da munição usada pela arma.
    # Pode ser um ID numérico de item, um material ou um tipo lógico,
    # dependendo de como seu plugin faz o mapeamento.
    ammo_type: 295

    # Item que aparece na mão do jogador em terceira pessoa (caso diferencie
    # visualmente do item real no inventário).
    hand_item: 1


    # ------------------------------------------------------------
    # OFFSET DE PRIMEIRA PESSOA (POSIÇÃO DO MODELO / CANO)
    # ------------------------------------------------------------
    first_view_caneoffset:
      # Ajuste X/Y/Z do modelo/cano em relação à câmera em primeira pessoa.
      x: 0.15
      y: -0.01
      z: 2.0

    # ------------------------------------------------------------
    # OFFSET DE TERCEIRA PESSOA (POSIÇÃO DO CANO NO MODELO DO PLAYER)
    # ------------------------------------------------------------
    third_view_caneoffset:
      # Posição relativa do cano para gerar partículas/projéteis em terceira pessoa.
      x: 0.16
      y: -0.5
      z: 2.4

    # ------------------------------------------------------------
    # OFFSET DE ZOOM (CASO TENHA MIRA / ADS)
    # ------------------------------------------------------------
    first_zoom_caneoffset:
      # Ajuste fino quando o jogador estiver “mirando” (zoom/ADS).
      x: 1.0
      y: -0.4
      z: 2.4


    # ------------------------------------------------------------
    # CONTROLES DE INPUT DA ARMA
    # ------------------------------------------------------------
    # Se o clique esquerdo pode ser usado para interações gerais.
    can_clickleft: false
    # Se o clique direito pode ser usado para interações gerais (ex.: zoom).
    can_clickright: true

    # Se a arma pode disparar com o botão esquerdo.
    can_shootleft: false
    # Se a arma pode disparar com o botão direito.
    can_shootright: true

    # Se a arma permite mirar (ADS) com o botão esquerdo.
    can_aimleft: false
    # Se a arma permite mirar (ADS) com o botão direito.
    can_aimright: false

    # Se esta arma suporta/ativa headshot (dano crítico na cabeça).
    can_headshot: false


    # ------------------------------------------------------------
    # DANO EM ÁREA / EXPLOSÕES (CASO A ARMA TENHA EXPLOSIVOS)
    # ------------------------------------------------------------
    # Raio de explosão (0 = sem explosão).
    explode_radius: 0
    # Dano base da explosão.
    explode_damage: 0
    # fireradius: 0  # Exemplo de campo opcional – comentado.


    # ============================================================
    # SEÇÃO SHOOT – COMPORTAMENTO DO DISPARO
    # ============================================================
    shoot:
      # Partícula ou trilha visual que segue o trajeto do projétil.
      trail: "CRIT"

      # Dano base causado por cada projétil que acerta o alvo.
      damage: 25

      # Porcentagem de penetração de armadura (0 = nenhuma, 1.0 = ignora tudo).
      armor_penetration: 0

      # Som reproduzido no momento do disparo.
      sound: "guns.aa12_tiro"
      # Volume do som de disparo (1.0 = volume normal).
      sound_volume: 1

      # Quantidade de projéteis disparados por clique (escopetas/shotguns).
      bullets_per_click: 10

      # Número de disparos em sequência automática a cada clique (burst fire).
      rounds_per_burst: 1

      # Quantidade de munição consumida a cada clique/disparo.
      ammo_amtneeded: 1

      # Tempo de espera entre cliques/disparos (ticks) – controla a cadência.
      delay_time: 25

      # Velocidade inicial do projétil.
      muzzle_speed: 30

      # Alcance máximo do projétil antes de desaparecer.
      max_distance: 22

      # Precisão base da arma (quanto menor, mais dispersão).
      accuracy: 0.20
      # Precisão quando a arma está em modo “mirado” (ADS).
      accuracy_aimed: 0.0
      # Precisão quando o jogador está agachado (cronched/crouched).
      acurracy_cronched: 0.0

      # Intensidade do recuo físico aplicado ao alvo/entidade atingida.
      knocback: 0

      # Intensidade de recuo visual/controle na arma do jogador.
      recoil: 0

      # Mensagem exibida quando a arma tenta disparar sem munição suficiente.
      out_of_ammomessage: "&4Fudeu Pode Corre Negada!"

      # Se true, exige uma permissão específica para utilizar a arma.
      needs_permission: false

      # Mensagem exibida quando o jogador não tem permissão para usar a arma.
      permission_message: "&cVocê não tem permissão para disparar com esta arma."


    # ============================================================
    # SEÇÃO RELOAD – RECARREGAMENTO DA ARMA
    # ============================================================
    reload:
      # Se true, permite recarregar ao jogar a arma no chão (drop).
      on_drop: true

      # Som executado durante a animação de recarga.
      sound: "guns.sniper_reload"

      # Tipo de recarga (NORMAL, TACTICAL, SHOTGUN, etc. dependendo da lógica).
      type: "NORMAL"

      # Duração total da recarga em ticks (50 ticks ≈ 2.5 segundos).
      time: 50

      # Se a arma utiliza carregador (magazine / clip) em vez de balas individuais.
      has_clip: true

      # Quantidade máxima de munição dentro do carregador.
      max_clipsize: 8
