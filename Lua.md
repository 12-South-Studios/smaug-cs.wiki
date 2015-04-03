One major change to this version of SmaugMUD has been the use of LUA (version 5.1) as the method for writing Area and other static data files.  I've had many years of experience working with Lua and integrating it into applications and I find it far more user-friendly and forgiving than structured data files that the majority of MUDs use.

This version of Smaug MUD uses two methods for object and data manipulation with Lua.  

1. Exposed static functions.  Generic static functions used for a variety of tasks including getting objects, creating objects, and even some conditionals such as IsCarrying.  These types of functions are all prefixed with "L" (e.g. LCreateMobile or LGetArea) and are found in code in the SmaugCS project (LuaHelpers folder).

1. .NET Properties/Functions.  Utilizing a third-party library (LuaInterface) and the types.lua file itself (which loads assemblies and data types for Lua), every property and function of standard .NET POCO objects (Plain Old CLR Object) are exposed.  This is useful for getting or setting values on Areas, Mobiles, Items, etc.

Here are a few examples.  The first is for creating a new skill.  Note the use of LCreateSkill to create the entity and then the use of the "." and ":" to access .NET properties and functions.

	skill = LCreateSkill("wrath of dominus", "spell", 109, 246, 51);
	skill:SetFlags("secretskill noscribe");
	skill:SetTargetByValue(2);
	skill.MinimumMana = 10;
	skill.SpellFunctionName = "spell_smaug";
	skill:AddAffect(CreateSmaugAffect("10", 13, "-75", -1));
	skill:AddAffect(CreateSmaugAffect("10", 31, "-3", -1));	

And another example, this time creating a room and populating it with resets.  AddExitToRoom, AddObjectToRoom and AddDoorReset are all local lua functions that take a reference to the object.

	room = LCreateRoom(10000, "A wood-paneled room", "inside", area.this);
	room.Description = [[This wood-paneled room is devoid of any furniture or decorations on the walls, 
	save for a large hearth.  A fire cackles merrily within the pit, spreading a welcome warmth to the room, 
	and causing shadows on the other walls to dance wildly.]];
	room:AddExtraDescription("hearth fireplace", [[A large, stone fireplace stands within the south wall 
	of the room.  It appears to be made of river stone, worn by years of water and later by the hands of many 
	visitors.  No decorations adorn the mantle atop the hearth.]]);
	AddExitToRoom(room, "east", 10001, "A wooden door is to the east", "isdoor closed");
	AddObjectToRoom(room, 10048, 10000, 1);	-- Fireplace
	AddDoorReset(room, "north", "closed");	-- Close the Door

    function AddObjectToRoom(roomRef, object, room, limit)
	newReset = LCreateReset("obj", 0, object, room, limit);
	reset.this = newReset;
	roomRef:AddReset(reset.this);
	return reset.this;
    end