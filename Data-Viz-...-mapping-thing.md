# user
1. user_id
1. username
1. password?
1. birthdate
1. email
1. ip_address
1. display_name
1. faction
1. user_pet_max_quantity
1. tutorial_mode

# currency
1. currency_id
1. currency_name (gold, gasitem, soliditem, liquiditem)

# pet
1. pet_id
1. species_name
1. mutates_into

# user_pet
1. user_pet_id
1. user_id
1. pet_id
1. name

# item
1. item_id
1. item_name
1. item_category_id

# item_category
1. item_category_id
1. item_category_desc

# user_items
1. user_item_id
1. user_id
1. item_id
1. quantity (should this be a thing or should this be done with group by...)

# auction
1. auction_id
1. user_id
1. item_id
1. quantity
1. end_dttm
1. buyout_user_id
1. auction_buyout_id

# auction_buyout
1. auction_buyout_id
1. auction_id
1. currency_id
1. quantity

# trade
1. trade_id
1. initiating_user_id
1. recipient_user_id
1. (want to be able to offer pets, currency, and items in the same trade)
1. created_dttm

# message
1. message_id
1. sender_user_id
1. recipient_user_id
1. message_text
1. created_dttm

# friend_request
1. friend_request_id
1. user_id
1. friend_user_id
1. accepted_flag
1. created_dttm

# forum
1. forum_id
1. forum_name

# thread
1. thread_id
1. thread_name
1. created_by_user_id
1. forum_id
1. created_dttm

# post
1. post_id
1. thread_id
1. post_text
1. created_by_user_id
1. created_dttm