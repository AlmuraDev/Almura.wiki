```yaml


date: 09-25-15
title: Morbus Leaves
type: leaves
texture: "cep_forester.png"
shape: "cep_forester_cube.shape"
coords:
    - 64 160 32 32
    - 64 160 32 32
creative-tab-name: building
show-in-creative-tab: true
hardness: 0.5
resistance: 1
level-required: 18
fuel:
    enabled: true
    max-burn-time: 100
light:
    emission: 0
    opacity: 0
    required:
        enabled: false
        min: 1
        max: 3
decay:
    enabled: true
    drops:
        almura\Building\CEP_Forester_wood20_sapling:
            amount: 1-2
            data: 0 
    prevents-decay:
        - stone
        - stonebrick_mossy
break:
    enabled: true
    tools:
        none:
            experience: 10-15
            exhaustion-change: 5-10
            drops:
                almura\Building\CEP_Forester_wood25_leaf:
                    amount: 1-2
                    data: 0
                    bonus:
                        enabled: false
                        amount: 1-5
                        chance: 10-15
recipes:
    0:
        type: shaped
        amount: 1
        data: 0
        ingredients:
            - air air air
            - air stone air
            - air sand air
    1:
        type: shapeless
        amount: 1
        data: 0
        ingredients:            
            - air stone air
            - air sand air
    2:
        type: smelt
        amount: 2
        data: 0
        input: sand
        experience: 10
```