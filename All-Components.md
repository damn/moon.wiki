
# nil
* :active-skill  
* :boolean  
* :components-ns  
* :cursors  
* :default-font  
* :entity-effects  
* :enum  
* :file  
* :flags  
* :fps  
* :full-screen?  
* :gui-view  
* :height  
* :image  
* :int  
* :map  
* :map-optional  
* :maxrange  
* :nat-int  
* :npc-dead  
* :npc-idle  
* :npc-moving  
* :npc-sleeping  
* :number  
* :one-to-many  
* :one-to-one  
* :player-dead  
* :player-idle  
* :player-item-on-cursor  
* :player-moving  
* :pos  
* :pos-int  
* :qualified-keyword  
* :quality-scaling  
* :size  
* :some  
* :sound  
* :string  
* :stunned  
* :tag  
* :tile-size  
* :title  
* :val-max  
* :views  
* :width  
* :world-height  
* :world-view  
* :world-width  

# app
* :app/context  
* :app/lwjgl3  

# base
* :base/stat-effect  

# body
* :body/flying?  
* :body/height  
* :body/width  

# context
* :context/assets  
* :context/config  
* :context/graphics  
* :context/screens  
* :context/tiled-map-renderer  
* :context/vis-ui  

# core.world
* :core.world/sub-screen  

# creature
* :creature/level  
* :creature/species  

# damage
* :damage/min-max  

# data
* :data/animation  

# e
* :e/assoc  
* :e/assoc-in  
* :e/create  
* :e/destroy  
* :e/dissoc  
* :e/dissoc-in  
* :e/update-in  

# effect
* :effect/projectile  
* :effect/spawn  
* :effect/target-all  
* :effect/target-entity  

# effect.entity
* :effect.entity/convert  
* :effect.entity/damage  
* :effect.entity/hp -> :base/stat-effect 
* :effect.entity/kill  
* :effect.entity/mana -> :base/stat-effect 
* :effect.entity/melee-damage  
* :effect.entity/movement-speed -> :base/stat-effect 
* :effect.entity/spiderweb  
* :effect.entity/stun  

# entity
* :entity/alert-friendlies-after-duration  

> Data: `:counter`/`:faction`. 
> After timer is finished, destroys this entity and alerts friendly faction entities in radius 4 via `[tx/event :alert]`.

* :entity/animation  

> Every frame assoces `:entity/image` of the current animation frame! So do not use `:entity/image` with this...

* :entity/body  
* :entity/clickable  
* :entity/delete-after-animation-stopped?  
* :entity/delete-after-duration  
* :entity/destroy-audiovisual  
* :entity/faction  
* :entity/id  
* :entity/image  
* :entity/inventory  
* :entity/line-render  
* :entity/modifiers  
* :entity/mouseover?  
* :entity/movement  
* :entity/player?  
* :entity/projectile-collision  
* :entity/skills  
* :entity/state  
* :entity/stats  
* :entity/string-effect  
* :entity/temp-modifier  
* :entity/uid  

# item
* :item/modifiers  
* :item/slot  

# main
* :main/sub-screen  

# modifier
* :modifier/armor-pierce  
* :modifier/armor-save  
* :modifier/attack-speed  
* :modifier/cast-speed  
* :modifier/damage-deal  
* :modifier/damage-receive  
* :modifier/hp  
* :modifier/mana  
* :modifier/movement-speed  
* :modifier/strength  

# op
* :op/inc  
* :op/max-inc -> :op/val-max 
* :op/max-mult -> :op/val-max 
* :op/mult  
* :op/val-inc -> :op/val-max 
* :op/val-max  
* :op/val-mult -> :op/val-max 

# options
* :options/sub-screen  

# projectile
* :projectile/max-range  
* :projectile/piercing?  
* :projectile/speed  

# properties
* :properties/app  
* :properties/audiovisuals  
* :properties/creatures  
* :properties/items  
* :properties/projectiles  
* :properties/skills  
* :properties/worlds  

# property
* :property/id  
* :property/pretty-name  

# screens
* :screens/main-menu -> :screens/stage 
* :screens/map-editor -> :screens/stage 
* :screens/options-menu -> :screens/stage 
* :screens/property-editor -> :screens/stage 
* :screens/stage  
* :screens/world -> :screens/stage 

# skill
* :skill/action-time  
* :skill/action-time-modifier-key  
* :skill/cooldown  
* :skill/cost  
* :skill/effects  
* :skill/start-action-sound  

# stats
* :stats/aggro-range  
* :stats/armor-pierce  
* :stats/armor-save  
* :stats/attack-speed  
* :stats/cast-speed  
* :stats/hp  
* :stats/mana  
* :stats/movement-speed  
* :stats/reaction-time  
* :stats/strength  

# tx
* :tx/add-skill  
* :tx/add-text-effect  
* :tx/add-to-world  
* :tx/apply-modifiers  
* :tx/audiovisual  
* :tx/creature  
* :tx/cursor  
* :tx/effect  
* :tx/event  
* :tx/item  
* :tx/line-render  
* :tx/msg-to-player  
* :tx/pickup-item  
* :tx/player-modal  
* :tx/position-changed  
* :tx/projectile  
* :tx/remove-from-world  
* :tx/remove-item  
* :tx/remove-item-from-widget  
* :tx/remove-skill  
* :tx/reverse-modifiers  
* :tx/set-item  
* :tx/set-item-image-in-widget  
* :tx/set-movement  
* :tx/shout  
* :tx/sound  
* :tx/stack-item  

# tx.action-bar
* :tx.action-bar/add  
* :tx.action-bar/remove  

# tx.entity.stats
* :tx.entity.stats/pay-mana-cost  

# widgets
* :widgets/player-message  

# world
* :world/components  
* :world/generator  
* :world/map-size  
* :world/max-area-level  
* :world/player-creature  
* :world/spawn-rate  
* :world/sub-screen  
* :world/tiled-map  
