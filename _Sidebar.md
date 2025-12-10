> aa12:
>     item:
>         ignore_itemdata: true
        type: 266
        name: "&7Level.5 &bAA-12"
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
        icon: "䠚䠛"
        type: "SHOTGUN"
        display: "&bAA-12  <@InClip : @InInventory>"
        display_name: "AA-12"
        biography:
            - ''
            - ''
        bullet_type: "ARROW"
        ammo_type: 295
        hand_item:  1
        first_view_caneoffset:
    
            x: 0.15
            y: -0.01
            z: 2
        third_view_caneoffset:
            x: 0.16
            y: -0.5
            z: 2.4
        first_zoom_caneoffset:
            x: 1
            y: -0.4
            z: 2.4
            
        can_clickleft: false
        can_clickright: true
        can_shootleft: false
        can_shootright: true
       
        can_aimleft: false
        can_aimright: false

        can_headshot: false
        
        explode_radius: 0
        explode_damage: 0
      #  fireradius: 0
   
   
        
        shoot: 
        
            trail: "CRIT"
            
            damage: 25
            armor_penetration: 0
            sound: "guns.aa12_tiro"
            sound_volume: 1
            
            bullets_per_click: 10
            rounds_per_burst: 1
            ammo_amtneeded: 1
            delay_time: 25
               
            muzzle_speed: 30
            max_distance: 22
           
            accuracy: 0.20
            accuracy_aimed: 0.0
            acurracy_cronched: 0.0
            knocback: 0
            recoil: 0
            
            out_of_ammomessage: "&4Fudeu Pode Corre Negada!"
            needs_permission: false
            permission_message: "&cVocê não tem permissão para disparar com esta arma."
        reload:
            on_drop: true
            sound: "guns.sniper_reload"
            type: "NORMAL"   
            time: 50
            has_clip: true
            max_clipsize: 8