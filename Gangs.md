# Persistent Gangs

Las Venturas Playground currently features temporary gangs. These can be created
in-game by any player, and persist until the last player part of the gang
disconnects from the server. The offered benefits are shared colors and a chat
private to members of the gang, and the player owning the Seti property.

We would like to revamp the gang system in order to accomodate for a richer
feature set, taking full advantage of our website and database.

## Proposed feature set

The following features are currently being considered for implementation. Each
will be detailed in its own section further down.

  1. In-game features
    1.1. Registering a gang
    1.2. Joining and leaving a gang
    1.3. Managing a gang
  2. Website features
    2.1. Additions to player profiles
    2.2. Gang profiles
    2.3. Managing a gang
  3. Administrative policies
    3.1. Reading and participating in gang conversations
    3.2. Changing gang members and settings
    3.3. Intervening with gang-related issues
    3.4. Dealing with inactive gangs

Note that we plan to implement these features iteratively - they will not all
be available at once.

### 1. In-game features

#### 1.1. Registering a gang

Any registered player can register a new gang in-game, providing they are not
yet part of another one.

Registering a gang will require the following information:

  * **Name**: Name of the gang. Must be between three and 24 characters in
    length, may contain all characters legal for nicknames in SA-MP with the
    addition of spaces, and must be unique among active gangs on the server.

  * **Goal**: Goal of the gang. Describes what the gang as a whole is trying to
    achieve. May be up to 140 characters in length, does not serve any normative
    purpose.

This information will be collected using a series of small dialogs. It will
immediately be written to the database afterwards.

Gangs will initially have two permission levels: Owner and Member. Owners can
modify all information, settings and members. Members can only leave.


#### 1.2. Joining and leaving a gang

Gang owners have the ability to invite players to the gang. Players can accept
this invitation if they are not part of another gang yet. When accepted, their
status will be reflected in their profile, and will persist between playing
sessions.

Players can leave the gang they're part of at any time by typing `/gang leave`.
If they are the only _owner_ of a gang, they will be asked to appoint another
_owner_ prior to their departure.

_Owners_ of a gang have the ability to remove _members_ of their gang at their
discretion. This can be done using a gang management feature in-game.

_Owners_ can dissolve a gang completely. The information will not be removed
from the database, in order to allow for recovery if this was done in error,
but all former _members_ will appear to be unaffiliated with any gang.


#### 1.3. Managing a gang

There are various settings available to gang _owners_ enabling them to manage
their gang, settings and members. This will be available per the `/gang manage`
command for settings, and `/gang members` command for members.

Initially, each gang will have a mutable _name_, _goal_ and _color_. The color
will apply to each _member_ of the gang as they join the server.

In the future, we plan to add a shared gang bank account, gang-specific spawn
weapons (paid for using said bank account), and in the long term bases with
objects, vehicles and weapons.

_Owners_ have the ability to modify the _members_ of their gang in-game as well.
This does not require the _member_ to be in-game at time of modification. They
can remove the _member_, or promote them to an _owner_.

_Owners_ have the ability to remove other _owners_. Gangs should only grant such
rights to those whom they unconditionally trust.


### 2. Website features

Beyond the in-game capabilities, gangs will also be prominently featured on the
website, notably in player and gang profiles.

#### 2.1. Additions to player profiles

Player profiles will include a new section for displaying a player's gang, as
well as their position (`owner` or `member`) and statistical ranking within it.

Visitors will be able to click through to the gang's profile.


#### 2.2. Gang profiles

Gangs will each receive an overview page listing its name and goal, _owners_ and
_members_ ordered by their statistical ranking on Las Venturas Playground.

Gangs will be ranked by the sum of the statistics of its individual members. We
do not distinguish between statistics (e.g. kills and deaths) made whilst the
player was part of the gang, or not.

An overview page will be made available on the website to browse between the
different existing gangs.


#### 2.3. Managing a gang

Gang owners, when logged in to the website, will gain the ability to modify
the settings and the members associated with their gang. This will be done
through a series of administrative pages.

Gang profiles can be made more interactive be allowing gangs to upload their
logo and make slight modifications to the color scheme of their gang profile.

When inviting a new player to their gang, the player will receive an e-mail that
they have to confirm in order to join. (This is an alternative to adding the
player to the gang whilst in-game.)


### 3. Administrative policies

Administrators and management members will gain functionality to manage and aid
persistent gangs. We will have to carefully consider whom will be granted which
rights, and how this will be announced to the affected parties.

#### 3.1. Reading and participating in gang conversations

Gang members can distribute messages among their in-game members by prefixing
their message with an `!`. These messages will, unconditionally, be visible to
administrators. Additionally, players owning the Seti property will be granted
the ability to see such messages as well.

Administrators will be able to participate in gang chats by prefixing their
message with `!!42`, where `42` is the ID of a player whom is part of the gang.

Changes in ownership of the Seti property will be clearly announced to gangs.
Administrators participating in gang chat will also be indicated as such.


#### 3.2. Changing gang members and settings

Management members will be given full access to the management interface for
each gang, including the ability to change settings, add or remove _members_ and
promote _members_ to _owners_.

These changes, like changes made by the _owners_, will be clearly announced to
the in-game _members_ of a gang. The announcements will carry an indication that
a Management member used their rights.

Administrators will not be granted any modification rights related to persistent
gangs for now. We may revisit this later, if solid use-cases arise.


#### 3.3. Intervening with gang-related issuess

In case of a dispute between gang members, Management members can intervene to
resolve the conflict in favor of whomever they see appropriate.

Examples of situations in which this may occur are inactive _owners_ (promoting
the most active remaining _member_), _owners_ that maliciously dissolve the gang
(restoring the gang to its previous state) and gangs using names they either
do not own, immitate other gangs or generally cause confusion.

#### 3.4. Dealing with inactive gangs

A gang will be considered to be inactive when none of its members has been in-
game for a period of three months. After this time, other people can claim the
gang's name, following which a Management member will rename the old gang.

In case only the gang's _owners_ are inactive, a Management member may promote
any _member_ of the gang to the _owner_ position. The _member_'s activity on
Las Venturas Playground, as well as their time with the gang, will be considered
for this. _Owners_ can rejoin the server and revoke this mutation in case they
disagree.


## Additional features

There are a number of additional features we are interested in developing to
further the gang experience on Las Venturas Playground. These features will have
to be thought out in much greater detail prior to being implemented.

### Gang finances and spawn settings

Gangs can be granted a shared bank account to which every member can deposit and
withdraw money. We might want to limit the maximum amount of money each member
can deposit, and provide a transaction log for providing transparency.

Such a bank account can enable further settings such as automated spawn weapons
and armour for the gang, vehicles and developing a base.


### Gang zones throughout the server

To enable a turf-like competition model, we can divide the map up in a number of
areas that gangs can own or lose depending on their activity in said area. When
an area is owned by a gang, we can change businesses (ammunations, bars) to send
a percentage of their profit to the gang's bank account, vehicle colors to be
biased to the gang's color and appearance of the gang's vehicles in the area.

An algorithm has to be developed here which decides ownership of which area. We
would like an area to be _developable_ - gangs start with a single turf, and can
grow their area through presence and acts of violence within neighbouring areas.
Areas should be shrunk automatically in event of gang inactivity.


### Gang bases and vehicles

It would be great if we could develop a mechanism for larger gangs to develop a
persistent presence in the midst of their turf, by creating a base. This base
would feature objects, vehicles and optional spawn positions for the members.

The interesting feature to develop here would be to decide how gangs can change
the design and composition of their gang's base. Would we need some sort of
object editor for that?

Gangs could be granted the option to choose their own vehicle, with colours and
modifications. This vehicle, then designated as the gang vehicle, can be spawned
on demand by its members (similar to `/inf`), and might show up occassionally
within the area owned by the gang.
