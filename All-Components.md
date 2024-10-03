
# Data Schema
* :boolean  
* :components-ns  
* :enum    
* :image  
* :int  
* :map  
* :map-optional  
* :nat-int  
* :number  
* :one-to-many  
* :one-to-one  
* :pos  
* :pos-int  
* :qualified-keyword  
* :some  
* :sound  
* :string  
* :val-max  
* :data/animation 

# Transactions (txs/effect)
* :e/assoc  
* :e/assoc-in  
* :e/create  
* :e/destroy  
* :e/dissoc  
* :e/dissoc-in  
* :e/update-in  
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
* :tx.action-bar/add  
* :tx.action-bar/remove  
* :tx.entity.stats/pay-mana-cost 



# entity
* :entity/animation  

> Every frame assoces `:entity/image` of the current animation frame! So do not use `:entity/image` with this...

* :entity/clickable  
* :entity/delete-after-animation-stopped?  
* :entity/delete-after-duration  
* :entity/destroy-audiovisual  
* :entity/faction  
* :entity/image  
* :entity/inventory  
* :entity/line-render  
* :entity/modifiers  
* :entity/movement  
* :entity/projectile-collision  
* :entity/skills  
* :entity/state  
* :entity/stats  
* :entity/string-effect  
* :entity/temp-modifier  
