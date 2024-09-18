
# nil
* :active-skill  
```
{}

```
* :boolean  
```
{}

```
* :components-ns  
```
{}

```
* :configs  
```
{:data :some}

```
* :cursors  
```
{:data :some}

```
* :default-font  
```
{:data [:map [:file :quality-scaling :size]]}

```
* :entity-effects  
```
{:data [:components-ns :effect.entity]}

```
* :enum  
```
{}

```
* :file  
```
{:data :string}

```
* :fps  
```
{:data :nat-int}

```
* :full-screen?  
```
{:data :boolean}

```
* :gui-view  
```
{:data [:map [:world-width :world-height]]}

```
* :height  
```
{:data :nat-int}

```
* :image  
```
{}

```
* :int  
```
{}

```
* :map  
```
{}

```
* :map-optional  
```
{}

```
* :maxrange  
```
{:data :pos}

```
* :nat-int  
```
{}

```
* :npc-dead  
```
{}

```
* :npc-idle  
```
{}

```
* :npc-moving  
```
{}

```
* :npc-sleeping  
```
{}

```
* :number  
```
{}

```
* :one-to-many  
```
{}

```
* :one-to-one  
```
{}

```
* :player-dead  
```
{}

```
* :player-idle  
```
{}

```
* :player-item-on-cursor  
```
{}

```
* :player-moving  
```
{}

```
* :pos  
```
{}

```
* :pos-int  
```
{}

```
* :qualified-keyword  
```
{}

```
* :quality-scaling  
```
{:data :pos-int}

```
* :size  
```
{:data :pos-int}

```
* :some  
```
{}

```
* :sound  
```
{}

```
* :string  
```
{}

```
* :stunned  
```
{}

```
* :tag  
```
{:data [:enum [:dev :prod]]}

```
* :tile-size  
```
{:data :pos-int}

```
* :title  
```
{:data :string}

```
* :val-max  
```
{}

```
* :views  
```
{:data [:map [:gui-view :world-view]]}

```
* :width  
```
{:data :nat-int}

```
* :world-height  
```
{:data :pos-int}

```
* :world-view  
```
{:data [:map [:tile-size :world-width :world-height]]}

```
* :world-width  
```
{:data :pos-int}

```

# app
* :app/context  
```
{:data
 [:map
  [:context/assets
   :context/config
   :context/graphics
   :context/screens
   [:context/vis-ui {:optional true}]
   [:context/tiled-map-renderer {:optional true}]]]}

```
* :app/lwjgl3  
```
{:data [:map [:fps :full-screen? :width :height :title]]}

```

# base
* :base/stat-effect  
```
{}

```

# body
* :body/flying?  
```
{:data :boolean}

```
* :body/height  
```
{:data :pos}

```
* :body/width  
```
{:data :pos}

```

# components.entity.shout
* :components.entity.shout/alert-friendlies-after-duration  
```
{}

```

# components.screens.main-menu
* :components.screens.main-menu/sub-screen  
```
{}

```

# components.screens.map-editor
* :components.screens.map-editor/sub-screen  
```
{}

```

# components.screens.options-menu
* :components.screens.options-menu/sub-screen  
```
{}

```

# components.screens.world
* :components.screens.world/sub-screen  
```
{}

```

# context
* :context/assets  
```
{:data :some}

```
* :context/config  
```
{:data [:map [:tag :configs]]}

```
* :context/graphics  
```
{:data [:map [:cursors :default-font :views]]}

```
* :context/screens  
```
{:data :some}

```
* :context/tiled-map-renderer  
```
{:data :some}

```
* :context/vis-ui  
```
{:data [:enum [:skin-scale/x1 :skin-scale/x2]]}

```

# creature
* :creature/level  
```
{:data :pos-int}

```
* :creature/species  
```
{:data [:qualified-keyword {:namespace :species}]}

```

# damage
* :damage/min-max  
```
{:data :val-max}

```

# data
* :data/animation  
```
{}

```
* :data/graphics  
```
{}

```

# effect
* :effect/projectile  
```
{:data [:one-to-one :properties/projectiles]}

```
* :effect/spawn  
```
{:data [:one-to-one :properties/creatures]}

```
* :effect/target-all  
```
{:data [:map [:entity-effects]]}

```
* :effect/target-entity  
```
{:doc
 "Applies entity-effects to a target if they are inside max-range & in line of sight.\n        Cancels if line of sight is lost. Draws a red/yellow line wheter the target is inside the max range. If the effect is to be done and target out of range -> draws a hit-ground-effect on the max location.",
 :data [:map [:entity-effects :maxrange]]}

```

# effect.entity
* :effect.entity/convert  
```
{:data :some}

```
* :effect.entity/damage  
```
{:data [:map [:damage/min-max]]}

```
* :effect.entity/hp -> :base/stat-effect 
```
{:data
 [:map-optional [:op/val-inc :op/val-mult :op/max-inc :op/max-mult]]}

```
* :effect.entity/kill  
```
{:data :some}

```
* :effect.entity/mana -> :base/stat-effect 
```
{:data
 [:map-optional [:op/val-inc :op/val-mult :op/max-inc :op/max-mult]]}

```
* :effect.entity/melee-damage  
```
{:data :some}

```
* :effect.entity/movement-speed -> :base/stat-effect 
```
{:data [:map [:op/mult]]}

```
* :effect.entity/spiderweb  
```
{:data :some}

```
* :effect.entity/stun  
```
{:data :pos}

```

# entity
* :entity/animation  
```
{:data :data/animation}

```
* :entity/body  
```
{:data [:map [:body/width :body/height :body/flying?]]}

```
* :entity/clickable  
```
{}

```
* :entity/delete-after-animation-stopped?  
```
{}

```
* :entity/delete-after-duration  
```
{}

```
* :entity/destroy-audiovisual  
```
{}

```
* :entity/faction  
```
{:data [:enum [:good :evil]]}

```
* :entity/id  
```
{}

```
* :entity/image  
```
{:data :image}

```
* :entity/inventory  
```
{:data [:one-to-many :properties/items]}

```
* :entity/line-render  
```
{}

```
* :entity/modifiers  
```
{:data [:components-ns :modifier]}

```
* :entity/mouseover?  
```
{}

```
* :entity/movement  
```
{}

```
* :entity/player?  
```
{}

```
* :entity/projectile-collision  
```
{}

```
* :entity/skills  
```
{:data [:one-to-many :properties/skills]}

```
* :entity/state  
```
{}

```
* :entity/stats  
```
{:data
 [:map
  [:stats/hp
   :stats/movement-speed
   :stats/aggro-range
   :stats/reaction-time
   [:stats/mana {:optional true}]
   [:stats/strength {:optional true}]
   [:stats/cast-speed {:optional true}]
   [:stats/attack-speed {:optional true}]
   [:stats/armor-save {:optional true}]
   [:stats/armor-pierce {:optional true}]]]}

```
* :entity/string-effect  
```
{}

```
* :entity/temp-modifier  
```
{}

```
* :entity/uid  
```
{}

```

# item
* :item/modifiers  
```
{:data [:components-ns :modifier]}

```
* :item/slot  
```
{:data
 [:enum
  (:inventory.slot/cloak
   :inventory.slot/chest
   :inventory.slot/helm
   :inventory.slot/necklace
   :inventory.slot/glove
   :inventory.slot/rings
   :inventory.slot/bag
   :inventory.slot/leg
   :inventory.slot/shield
   :inventory.slot/weapon
   :inventory.slot/boot)]}

```

# modifier
* :modifier/armor-pierce  
```
{:data [:map-optional [:op/inc]]}

```
* :modifier/armor-save  
```
{:data [:map-optional [:op/inc]]}

```
* :modifier/attack-speed  
```
{:data [:map-optional [:op/inc]]}

```
* :modifier/cast-speed  
```
{:data [:map-optional [:op/inc]]}

```
* :modifier/damage-deal  
```
{:data
 [:map-optional [:op/val-inc :op/val-mult :op/max-inc :op/max-mult]]}

```
* :modifier/damage-receive  
```
{:data [:map-optional [:op/max-inc :op/max-mult]]}

```
* :modifier/hp  
```
{:data [:map-optional [:op/max-inc :op/max-mult]]}

```
* :modifier/mana  
```
{:data [:map-optional [:op/max-inc :op/max-mult]]}

```
* :modifier/movement-speed  
```
{:data [:map-optional [:op/inc :op/mult]]}

```
* :modifier/strength  
```
{:data [:map-optional [:op/inc]]}

```

# op
* :op/inc  
```
{:data :number}

```
* :op/max-inc -> :op/val-max 
```
{:data :int}

```
* :op/max-mult -> :op/val-max 
```
{:data :number}

```
* :op/mult  
```
{:data :number}

```
* :op/val-inc -> :op/val-max 
```
{:data :int}

```
* :op/val-max  
```
{}

```
* :op/val-mult -> :op/val-max 
```
{:data :number}

```

# projectile
* :projectile/max-range  
```
{:data :pos-int}

```
* :projectile/piercing?  
```
{:data :boolean}

```
* :projectile/speed  
```
{:data :pos-int}

```

# properties
* :properties/app  
```
{:data [:map [:app/lwjgl3 :app/context :property/id]]}

```
* :properties/audiovisuals  
```
{:data [:map [:tx/sound :entity/animation :property/id]]}

```
* :properties/creatures  
```
{:data
 [:map
  [:entity/body
   :property/pretty-name
   :creature/species
   :creature/level
   :entity/animation
   :entity/stats
   :entity/skills
   [:entity/modifiers {:optional true}]
   [:entity/inventory {:optional true}]
   :property/id]]}

```
* :properties/items  
```
{:data
 [:map
  [:property/pretty-name
   :entity/image
   :item/slot
   [:item/modifiers {:optional true}]
   :property/id]]}

```
* :properties/projectiles  
```
{:data
 [:map
  [:entity/image
   :projectile/max-range
   :projectile/speed
   :projectile/piercing?
   :entity-effects
   :property/id]]}

```
* :properties/skills  
```
{:data
 [:map
  [:entity/image
   :property/pretty-name
   :skill/action-time-modifier-key
   :skill/action-time
   :skill/start-action-sound
   :skill/effects
   [:skill/cooldown {:optional true}]
   [:skill/cost {:optional true}]
   :property/id]]}

```
* :properties/worlds  
```
{:data
 [:map
  [:world/generator
   :world/player-creature
   [:world/tiled-map {:optional true}]
   [:world/map-size {:optional true}]
   [:world/max-area-level {:optional true}]
   [:world/spawn-rate {:optional true}]
   :property/id]]}

```

# property
* :property/id  
```
{:data [:qualified-keyword]}

```
* :property/pretty-name  
```
{:data :string}

```

# screens
* :screens/main-menu -> :screens/stage-screen 
```
{}

```
* :screens/map-editor -> :screens/stage-screen 
```
{}

```
* :screens/options-menu -> :screens/stage-screen 
```
{}

```
* :screens/property-editor -> :screens/stage-screen 
```
{}

```
* :screens/stage-screen  
```
{}

```
* :screens/world -> :screens/stage-screen 
```
{}

```

# skill
* :skill/action-time  
```
{:data :pos}

```
* :skill/action-time-modifier-key  
```
{:data [:enum [:stats/cast-speed :stats/attack-speed]]}

```
* :skill/cooldown  
```
{:data :nat-int}

```
* :skill/cost  
```
{:data :nat-int}

```
* :skill/effects  
```
{:data [:components-ns :effect]}

```
* :skill/start-action-sound  
```
{:data :sound}

```

# stats
* :stats/aggro-range  
```
{:data :nat-int}

```
* :stats/armor-pierce  
```
{:data :number}

```
* :stats/armor-save  
```
{:data :number}

```
* :stats/attack-speed  
```
{:doc
 "action-time divided by this stat when a skill is being used.\n          Default value 1.\n\n          For example:\n          attack/cast-speed 1.5 => (/ action-time 1.5) => 150% attackspeed.",
 :data :pos}

```
* :stats/cast-speed  
```
{:doc
 "action-time divided by this stat when a skill is being used.\n          Default value 1.\n\n          For example:\n          attack/cast-speed 1.5 => (/ action-time 1.5) => 150% attackspeed.",
 :data :pos}

```
* :stats/hp  
```
{:data :pos-int}

```
* :stats/mana  
```
{:data :nat-int}

```
* :stats/movement-speed  
```
{:data :pos}

```
* :stats/reaction-time  
```
{:data :pos-int}

```
* :stats/strength  
```
{:data :nat-int}

```

# tx
* :tx/add-skill  
```
{}

```
* :tx/add-text-effect  
```
{}

```
* :tx/add-to-world  
```
{}

```
* :tx/apply-modifiers  
```
{}

```
* :tx/assoc  
```
{}

```
* :tx/assoc-in  
```
{}

```
* :tx/audiovisual  
```
{}

```
* :tx/create  
```
{}

```
* :tx/creature  
```
{}

```
* :tx/cursor  
```
{}

```
* :tx/destroy  
```
{}

```
* :tx/dissoc  
```
{}

```
* :tx/dissoc-in  
```
{}

```
* :tx/effect  
```
{}

```
* :tx/event  
```
{}

```
* :tx/item  
```
{}

```
* :tx/line-render  
```
{}

```
* :tx/msg-to-player  
```
{}

```
* :tx/pickup-item  
```
{}

```
* :tx/player-modal  
```
{}

```
* :tx/position-changed  
```
{}

```
* :tx/projectile  
```
{}

```
* :tx/remove-from-world  
```
{}

```
* :tx/remove-item  
```
{}

```
* :tx/remove-item-from-widget  
```
{}

```
* :tx/remove-skill  
```
{}

```
* :tx/reverse-modifiers  
```
{}

```
* :tx/set-item  
```
{}

```
* :tx/set-item-image-in-widget  
```
{}

```
* :tx/set-movement  
```
{}

```
* :tx/shout  
```
{}

```
* :tx/sound  
```
{:data :sound}

```
* :tx/stack-item  
```
{}

```
* :tx/update-in  
```
{}

```

# tx.action-bar
* :tx.action-bar/add  
```
{}

```
* :tx.action-bar/remove  
```
{}

```

# tx.entity.stats
* :tx.entity.stats/pay-mana-cost  
```
{}

```

# widgets
* :widgets/player-message  
```
{}

```

# world
* :world/components  
```
{:data [:map []]}

```
* :world/content-grid  
```
{}

```
* :world/ecs  
```
{}

```
* :world/effect-handler  
```
{}

```
* :world/explored-tile-corners  
```
{}

```
* :world/generator  
```
{:data
 [:enum
  [:world.generator/tiled-map
   :world.generator/modules
   :world.generator/uf-caves]]}

```
* :world/grid  
```
{}

```
* :world/map-size  
```
{:data :pos-int}

```
* :world/max-area-level  
```
{:data :pos-int}

```
* :world/player-creature  
```
{:data :some}

```
* :world/raycaster  
```
{}

```
* :world/spawn-rate  
```
{:data :pos}

```
* :world/tiled-map  
```
{:data :string}

```
* :world/time  
```
{}

```
* :world/widgets  
```
{}

```
