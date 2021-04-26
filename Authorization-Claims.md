<h1>Authorization Claims</h1>

Claims represent different permissions within the bots. Claims are added to different roles and anyone that has that role is granted access to the functionality/commands that that claim authorizes.

Anyone with admins perms is automatically granted all claims irregardless of their other roles.

The current available claims are

* <b>designated_channel_view</b> : Allows for viewing of available and assigned designated channels in a server
* <b>designated_channel_modify</b> : Allows for adding and removing designations from channels in a server
* <b>custom_prefix_set</b> : Allows for the prefix the Clembot responds to in a server to be set
* <b>welcome_message_view</b> : Allows for the welcome message dmd to the new members to be viewed
* <b>welcome_message_modify</b> : Allows for the welcome message dmd to the new members to be set
* <b>tag_add</b> : Allows tags to be added in a server
* <b>tag_delete</b> : Allows other peoples tags to be deleted in a server
* <b>assignable_roles_add</b> : Allows for adding a role as assignable
* <b>assignable_roles_delete</b> : Allows for removing a role as assignable
* <b>delete_message</b> : Allows for deletion of any message that Clembot reacts with a trashcan too
* <b>emote_add</b> : Allows for use of the emote add command
* <b>claims_view</b> : Allows for viewing of claims that a user or role has
* <b>claims_modify</b> : Allows for modifying the assigned claims of a role
* <b>manage_class_add</b> : Allows for usage of the class creation wizard
* <b>moderation_warn</b> : Allows for usage of the warn command
* <b>moderation_mute</b> : Allows for usage of the mute command
* <b>moderation_ban</b> : Allows for usage of the ban command
* <b>moderation_infraction_view</b> : Allows for usage of the infractions command to list a given users warnings


To add a claim to a role run the command 

`<prefix>claims add <claim> @role`

To remove a claim from a role run the command 

`<prefix>claims delete <claim> @role`

To list all claims on a user or role run

`<prefix>claims list @role` or `<prefix>claims list @user`