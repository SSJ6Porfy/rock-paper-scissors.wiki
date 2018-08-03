
# Users
	
Column Name | Data Type | Details |
------------|-----------|---------|
Id | integer | Null: False, Primary Key |
Username | string | Null: False
Email | string | Null: False
Password_Digest | string | Null: False
session_token | string | Null: False, Unique: True, Indexed
Phone | string | Null: False
Wins | string | Null: False
Loss | string | Null: False
TimeStamps | datetime | Null: False

# Games
	
Column Name | Data Type | Details |
------------|-----------|---------|
Id | integer | Null: False, Primary Key 
player_one_id | integer | Null: False
player_two_id | integer | Null: False
moves | array | Null: False
complete | boolean | Null: False
winner | integer | Null: False

