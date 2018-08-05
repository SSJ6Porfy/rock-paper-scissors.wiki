# Users
	
Column Name | Data Type | Details |
------------|-----------|---------|
id | integer | Null: False, Primary Key |
username | string | Null: False
email | string | Null: False
password_Digest | string | Null: False
session_token | string | Null: False, Unique: True, Indexed
phone | string | Null: False
wins | string | Null: False
loss | string | Null: False
timeStamps | datetime | Null: False

# Games
	
Column Name | Data Type | Details |
------------|-----------|---------|
id | integer | Null: False, Primary Key 
player_one_id | integer | Null: False
player_two_id | integer | Null: False
moves | array | Null: False
complete | boolean | Null: False
winner | integer | Null: False

# Exercises
	
Column Name | Data Type | Details |
------------|-----------|---------|
id | integer | Null: False, Primary Key
owner_id | integer | Null: False,
winner_id | integer | Null: False, 
type | string | Null: False,
balance_owed | integer | Null: False,
complete | boolean | Null: False,