///////////////////////////////////////////////////////////////////////////////////////////////////////
//-------------------------------- EVENTS ---------------------------------------------------------------
///////////////////////////////////////////////////////////////////////////////////////////////////////

//sends when player shows card, it defines that player started targetting
EventType BCCG_BATTLE_SHOW_CARD;

//sends when player played card
EventType BCCG_BATTLE_SOMEONE_PLAYED_CARD;

//sends when influence should be removed
EventType BCCG_INFLUENCE_ABOUT_TO_BE_REMOVED;

//sends when influence push method has been invoked
EventType BCCG_INFLUENCE_PUSH_EVT;

//sends when controller has ended
EventType BCCG_DUNGEON_CONTROLLER_ENDED;

//sends when monster has been killed
EventType BCCG_DUNG_MONSTER_KILLED;

//sends when card has been moved
EventType BCCG_CHAR_DUNG_COMPONENT_CARD_MOVED;

//sends when character has been killed
EventType BCCG_DUNG_CHARACTER_KILLED;

//sends when card was added to character
EventType BCCG_CHAR_DUNG_COMPONENT_CARD_ADDED;

//sends when character params has been changed
EventType BCCG_CHAR_DUNG_COMPONENT_PARAM_CHANGED;

//sends when card was played
EventType BCCG_BATTLE_CARD_PLAYED;

//sends when controller has started
EventType BCCG_DUNGEON_CONTROLLER_STARTED;

//sends when player has hide the card
EventType BCCG_BATTLE_HIDE_CARD;

//sends when character discarder or shuffled cards
EventType BCCG_CHAR_DUNG_COMPONENT_DISCARD_SHUFFLED;

//sends when influence instance has been changed
EventType BCCG_INFLUENCE_INSTANCE_CHANGED;

//sends when influence group has been changed
EventType BCCG_INFLUENCE_GROUP_CHANGED;

//sends when influence has been used
EventType BCCG_INFLUENCE_INSTANCE_USED;

//sends when study cost has been changed
EventType BCCG_STUDY_COST_CHANGED;

//sends when card has been moved
EventType BCCG_BATTLE_REQUEST_CARD_MOVE;

//sends after card move
EventType BCCG_PROCESS_CARD_MOVE_REQUESTS_EVT;