```yaml

## CONFIG.YML

#
# --------------------------------------------------------------------------------------- #
#   ▄████████  ▄█          ▄████████ ███▄▄▄▄      ▄████████         ▄███████▄    ▄████████  ▄██████▄
#  ███    ███ ███         ███    ███ ███▀▀▀██▄   ███    ███        ███    ███   ███    ███ ███    ███
#  ███    █▀  ███         ███    ███ ███   ███   ███    █▀         ███    ███   ███    ███ ███    ███
#  ███        ███         ███    ███ ███   ███   ███               ███    ███  ▄███▄▄▄▄██▀ ███    ███
#  ███        ███       ▀███████████ ███   ███ ▀███████████      ▀█████████▀  ▀▀███▀▀▀▀▀   ███    ███
#  ███    █▄  ███         ███    ███ ███   ███          ███        ███        ▀███████████ ███    ███
#  ███    ███ ███▌    ▄   ███    ███ ███   ███    ▄█    ███        ███          ███    ███ ███    ███
#  ████████▀  █████▄▄██   ███    █▀   ▀█   █▀   ▄████████▀        ▄████▀        ███    ███  ▀██████▀
# ------------------------------------------------------------------------------███----███#
#
Clans:
  #################################
  ##                             ##
  ## Allow plugin update checks? ##
  ##                             ##
  #################################
  check-version: true

  ############################################################
  ## Select a language for the configuration automatically! ##
  ## Current turned in languages are: en-US, pt-BR          ##
  ############################################################
  lang: 'en-US'

  ############################################################
  ## A single timer runs the whole show! Decide how frequent##
  ## the timer runs here!                                   ##
  ############################################################
  timer:
    # Valid thresholds: [ MILLISECONDS, SECONDS, MINUTES, HOURS, DAYS ]
    threshold: MILLISECONDS
    time-span: 40

  ##############################################
  ##                                          ##
  ## Max amount of clans the server can have. ##
  ##                                          ##
  ##############################################
  max-clans: 60

  #################################
  ##                             ##
  ## Modify clan pvp mode change ##
  ##          settings.          ##
  ##                             ##
  #################################
  mode-change:
    # Change what pvp mode a clan gets put in on creation {Valid types = peace, war}
    default: peace
    # Allow a cooldown every use of mode switch? If so how long.
    timer:
      use: true
      cooldown: '0d 0hr 30m 0s'
    # Charge for pvp mode change? If so how much.
    charge: false
    amount: 420.0

  #################################
  ##                             ##
  ##      Relation Settings      ##
  ##                             ##
  #################################
  relations:
    enemy:
      # Allow players to modify enemy relations with a fully offline clan?
      cancel-if-empty: true
    ally:
      # Allow players to modify alliance relations with a fully offline clan?
      cancel-if-empty: true

  ######################################
  ##                                  ##
  ## Clan pre-creation settings apply ##
  ##                                  ##
  ######################################
  creation:
    charge: false
    amount: 420.0
    # Only allow players to create clans every so often?
    cooldown:
      enabled: true
      # After how long in seconds will the cooldown expire?
      time: 120

  ########################
  ##                    ##
  ## Clan bank settings ##
  ##                    ##
  ########################
  banks:
    # Allow clans to enable the bank functions?
    enabled: true
    # Let a clans bank balance effect their total power level.
    influence: true
    # Configure starting balance of clan banks
    starting-balance: 0
    # Optionally set the maximum balance of clan banks
    #    maximum-balance: 10000000000.00 # Uncomment this line to activate
    # 0 - Silent, 1 - Successful and cancelled transaction, 2 - ALL transactions
    log-level: 0
    # Manage default clan bank access permissions
    default-access:
      balance: 0  # Clan rank 0 or higher can access bank balance
      deposit: 1  # Clan rank 1 or higher can deposit
      withdraw: 2 # Clan rank 2 can withdraw
      view-log: 3 # Clan rank 3 can view transaction log

  ###########################
  ##                       ##
  ## Clan WORLD whitelist. ##
  ##                       ##
  ###########################
  world-whitelist: [ "world", "world_nether", "world_the_end" ]

  ##########################
  ##                      ##
  ## Clan NAME blacklist. ##
  ##                      ##
  ##########################
  # Any words here found within a clans name will NOT be tolerated and an optional action will be enforced upon use.
  name-blacklist:
    faggot:
      action: 'kick {PLAYER} This type of name use is not allowed!'
    nigger:
      action: 'ban {PLAYER} This type of name use is not allowed!'

  ##########################
  ##                      ##
  ## Clan COLOR blacklist. ##
  ##                      ##
  ##########################
  # Any color-codes attempted to be used from this list will NOT be allowed.
  color-blacklist: [ "&k" ]

  #########################
  ##                     ##
  ## Clan claim settings ##
  ##                     ##
  #########################
  land-claiming:
    allow: true
    # Charge users to claim land.
    charge: false
    # The amount to charge users for +1 land.
    amount: 420.0
    # NEW! Modes: [PERCENTAGE, ADD, STATIC] Use along-side claim charging for a more in depth cost system!
    # PERCENTAGE will use a configurable percentage for the progressive equation, (current_claims * charge) * percentage
    # STATIC use the exact amount configured above for cost, (charge)
    # ADD use claim amount * charge amount. (current_claims * charge)
    mode: PERCENTAGE
    percent: 10
    # Change the minimum clearance level needed to claim/un-claim land.
    clearance: 2
    # Change the minimum clearance level needed to un-claim all owned land.
    unclaim-all-clearance: 2
    # Allow nether portals to be generated within clan claims.
    ports-in-claims: true
    # Allow clan member size and clan bank to decide claim amounts.
    claim-influence:
      allow: true
      ## NORMAL = Depend on a clans bank balance for obtaining land.
      ## LOW = Assist the base multiplier and all other power additions for no / slower bank situations.
      dependence: NORMAL
    # All claims must be connected to their initial claim.
    claim-connections: true
    # Turn on or off titles as players traverse land-scape.
    send-titles: true
    # Turn on or off the messages that get sent in chat when you traverse.
    send-messages: true
    # Use an alternate detection system for bucket interaction. (Use only if players can still place water and lava in claims; primarily w/ EssentialsX)
    debug: false
    # Set a cooldown for when players over-power a specified amount of land.
    over-powering:
      cooldown:
        # Use cooldown?
        enabled: true
        # How long will the cooldown last in seconds?
        length: 920
        # After how many un-claims will the cooldown trigger?
        after-uses: 4
    # Change the information displayed to the player
    in-land:
      # {0} = Claim owner
      title: '&3&oOwned land &6{0}'
      sub-title: 'This land is owned by &b{0}'
      message: '&7You are now entering {0}&7''s land'
    wilderness:
      title: 'Leaving &6{0}'
      sub-title: 'Leaving {0}''s land'
      message: '&7Now leaving {0}&7''s land'

  #################################
  ##                             ##
  ## Clan friendly-fire settings ##
  ##                             ##
  #################################
  friendly-fire:
    clearance: 3
    # Allow a cooldown every use of friendly fire? If so how long.
    timer:
      use: false
      cooldown-in-seconds: 120

  ##########################
  ##                      ##
  ## Raid-shield settings ##
  ##                      ##
  ##########################
  raid-shield:
    # Allow the raid-shield to run, enabling claim raiding?
    allow: true
    # This section is crucial. It tells the shield events what world to base the time off of.
    main-world: 'world'
    # Default: 0 for dawn
    up-time: 0
    # Default: 13000 for dusk
    down-time: 13000
    # Allow land over-powering while the shield is up.
    claiming: false
    # Clans will only be able to over-claim enemy clans with this option turned on.
    claiming-only-enemy: true
    # Allow chat messages to receive
    send-messages: true
    # Change the messages for the raid-shield announcements, {0} = Configured prefix
    messages:
      enabled: '{0} &8» &aRaid shield enabled.'
      disabled: '{0} &8» &cRaid shield lifted.'


  ##################################
  ##                              ##
  ## Clan miscellaneous clearance ##
  ##           section.           ##
  ##                              ##
  ##################################

  ##----------------------------( Clearance start )----------------------------##
  ## Clearance levels: [Member: 0, Moderator: 1, Admin: 2, Owner:3]

  # Change the minimum clearance required to change the clans name.
  rename-clearance: 3

  # Change the minimum clearance required to change the clans name COLOR.
  recolor-clearance: 1

  # Change the minimum clearance level needed to kick other clan members.
  kick-clearance: 2

  # Change the minimum clearance needed to promote/demote clan members.
  position-clearance: 2

  # Change the minimum clearance needed to effectively use /c logo apply
  logo-apply-clearance: 2

  # Change the minimum clearance needed to apply printed logos
  logo-upload-clearance: 2

  # Change the minimum clearance needed to edit/create new drawing templates.
  logo-edit-clearance: 1

  # Change the minimum clearance needed to select custom colors for the insignia color pallet.
  logo-color-clearance: 1

  # Change the minimum clearance needed to print out drawings for public use.
  logo-print-clearance: 1

  # Change the minimum clearance needed to update the clan description.
  description-clearance: 3

  # Change the minimum clearance needed to view & change the clans password.
  password-clearance: 2

  # Change the minimum rank clearance needed to update the clan base.
  base-clearance: 1

  # Change the minimum rank clearance needed to invite players to the clan.
  invite-clearance: 1

  # Change the minimum rank clearance needed to change the clans pvp mode.
  mode-clearance: 2
  ##----------------------------( Clearance end )----------------------------##

  ###################################
  ##                               ##
  ## Clan war (TDM) & pvp settings ##
  ##                               ##
  ###################################
  war:
    # If someone is getting spawn camped penalize the attacker?
    killstreak:
      # The amount of kills to call for.
      amount: 7
      # The amount of time to call for.
      time-span: 5
      # The time threshold to calculate in
      # Valid thresholds: [ SECONDS, MINUTES, HOURS, DAYS ]
      threshold: SECONDS
      # The amount of power to take
      deduction: 2.15
      # If the attacker is in a clan, allow clans to deduct power based off the given information?
      penalize: true
    # Blocked commands while in a war
    blocked-commands: [ "clan base", "spawn", "home" ]
    # NEW! Configure extra win/loss power rewards.
    conclusion:
      winning: 0.0
      losing: 1.5
    # Change the max amount of clans allowed within a clan war. Hard-cap = 4
    max-clans: 2
    # The amount of members queued required to start a war.
    que-needed: 4
    # The amount of seconds to wait when a war is ready to start.
    start-wait: 61
    # The max duration a clan war can be in seconds.
    max-length: 240
    # The max amount of points a team can get before the winner is concluded.
    max-points: 24

#-------------------------------------------------------------------
#
#-------------------------------------------------------------
#     ▄████████  ▄██████▄     ▄████████   ▄▄▄▄███▄▄▄▄      ▄████████     ███
#    ███    ███ ███    ███   ███    ███ ▄██▀▀▀███▀▀▀██▄   ███    ███ ▀█████████▄
#    ███    █▀  ███    ███   ███    ███ ███   ███   ███   ███    ███    ▀███▀▀██
#   ▄███▄▄▄     ███    ███  ▄███▄▄▄▄██▀ ███   ███   ███   ███    ███     ███   ▀
#  ▀▀███▀▀▀     ███    ███ ▀▀███▀▀▀▀▀   ███   ███   ███ ▀███████████     ███
#    ███        ███    ███ ▀███████████ ███   ███   ███   ███    ███     ███
#    ███        ███    ███   ███    ███ ███   ███   ███   ███    ███     ███
#    ███         ▀██████▀    ███    ███  ▀█   ███   █▀    ███    █▀     ▄████▀
#----------------------------███----███-----------------------
#
#-------------------------------------------------------------------
Formatting:
  # Let the plugin include native chat formatting? If your chat plugin uses BaseComponents for formatting this will not work by default,
  # and you'll need to use the placeholders from the wiki within your chat management plugin.
  allow: true
  # What kind of file type should clans use for clan data?
  #
  # If you are wanting to convert your in game data first go in game, use '/cla copy' after you do that
  # bring your server to a complete stop then change this value to JSON. After doing that delete the old yml files
  # and start your server! (Json -> Yaml works now too!)
  #
  # Valid types = [ YAML, JSON ]
  file-type: YAML
  # Allow the usage of "&" symbols in clan names.
  symbols: false
  # Change the return result for null placeholders.
  empty-placeholder: 'N/A'
  # Allow clans to put prefixes before player names above heads.
  nametag-prefix:
    use: true
    # {0} = Clan color, {1} = Clan name
    text: '&7[{0}{1}&7] '
  # Change number formatting lang. [en = English, fr = French, de = german, nl = Dutch]
  locale: en
  # Change the max size a clan tag can be.
  tag-size: 15
  # Change the /clan info format to something simpler?
  pretty-info: true
  # Do things like debug possible corrupt clans on server start? (Displays info in console & log)
  console-debug: false
  # Allow console to spy on messages from clan/ally chat channels
  chat-spy-console: true
  # Change the format for the /clan message command
  chat-message-format: '&7{0} say''s :'
  # Allow clans to use gradients for clan coloring?
  gradient-name-coloring: true
  # Change the prefix displayed for the plugin messaging.
  prefix:
    prefix: '&7['
    text: '&6&lClans'
    suffix: '&7]&r'
  # Set custom command aliases.
  # NOTE: REQUIRES a full server restart.
  aliase:
    - guild

  # Change the formatting for different chat channels
  Chat:
    # Rank presentation style
    # Example w/ WORDLESS: (•❂•) [Test] <Hempfest> Hello world!
    rank-style: WORDLESS
    # NEW! This option enabled allows you to provide your own custom formatting using placeholders! Customize in the 'Channel' section.
    # Enabling this option removes the default formatting all together, allowing you to customize your chat similar to a chat control plugin.
    # Normal placeholders will work from either PlaceholderAPI or Labyrinth such as %player_name% or ones from plugins like ClansPro including %clanspro_clan_name%
    standalone: false
    Styles:
      Full:
        # Note: Changing these styles will have an effect regardless of rank style.
        # They are displayed in certain areas of the plugin.
        Member: 'Member'
        Moderator: 'Moderator'
        Admin: 'Admin'
        Owner: 'Owner'
      Wordless:
        Member: '•'
        Moderator: '••'
        Admin: '•••'
        Owner: '&4•❂•'
    Channel:
      # {0} = Clan rank formatting, {1} = Clan name w/ color
      # Example w/ WORDLESS: (•❂•) [Test] <Hempfest> Hello world!
      # This section is useless when used in tandem with some chat plugins!
      global: '&8(&b{0}&8)&r &8[&3{1}&8]&r'

      clan:
        # {0} = Player name, {1} = Clan name colored, {2} = Clan color, {3} = Player rank, {4} = Clan name colorless
        prefix: '&8(&3&lCC&8) &b{0} '
        divider: '&8: &r'
        highlight: '&8({2}{1}&8)'
        hover: 'My clan rank is: &a{3}'
        # NEW! Words used from here will be filtered in game!
        filters:
          faggot: 'cake'
          nigger: 'cheese'

      ally:
        # {0} = Player name, {1} = Clan name colored, {2} = Clan color, {3} = Player rank, {4} = Clan name colorless
        prefix: '&8(&2&lAC&8) &b{0} '
        divider: '&8: &r'
        highlight: '&8({2}{1}&8)'
        hover: 'My clan rank is: &d{3}'
        # NEW! Words used from here will be filtered in game!
        filters:
          faggot: 'cake'
          nigger: 'cheese'
#-------------------------------------------------------------------
#
#----------------------------------------------------------------
#     ▄████████ ████████▄  ████████▄   ▄██████▄  ███▄▄▄▄      ▄████████
#    ███    ███ ███   ▀███ ███   ▀███ ███    ███ ███▀▀▀██▄   ███    ███
#    ███    ███ ███    ███ ███    ███ ███    ███ ███   ███   ███    █▀
#    ███    ███ ███    ███ ███    ███ ███    ███ ███   ███   ███
#  ▀███████████ ███    ███ ███    ███ ███    ███ ███   ███ ▀███████████
#    ███    ███ ███    ███ ███    ███ ███    ███ ███   ███          ███
#    ███    ███ ███   ▄███ ███   ▄███ ███    ███ ███   ███    ▄█    ███
#    ███    █▀  ████████▀  ████████▀   ▀██████▀   ▀█   █▀   ▄████████▀
#----------------------------------------------------------------
#
#-------------------------------------------------------------------
Addon:
  ##############################################################
  ##                                                          ##
  ## Requires Vault or Enterprise. Place bounties on players! ##
  ##                                                          ##
  ##############################################################
  Bounty:
    enabled: true
    settings:
      # Choose where the rewarded money gets sent. To the killer or the killers clan?
      # Valid types: [ PLAYER, CLAN ]
      deposit-type: PLAYER
      # Whether or not to announce retrieval of the bounty globally.
      announce-defeat: true
      # Turning this to false will take the money from the players clan bank if possible or if not in a clan no money will be taken from the killed player.
      # Otherwise the money will be taken from the killed player's wallet.
      take-from-killed: true
      # The message broadcast when a bounty gets called on a player.
      called-message: '&6{PLAYER} &7from clan {CLAN} put a bounty on {TARGET} for &6&l$&e{BOUNTY}'
      # The message broadcast when a players bounty gets collected.
      defeat-message: '&c&o{KILLER} from clan {KILLER_CLAN} collected the &6${BOUNTY} &c&obounty for killing {PLAYER}'
  ##################################################################
  ##                                                              ##
  ## Allows users to see chunk borders in relation to clan status ##
  ##                                                              ##
  ##################################################################
  Borders:
    enabled: true
  #####################################################
  ##                                                 ##
  ##        An ms5984 (Regurgitator) original        ##
  ##   Map surrounding chunks around you and display ##
  ##          information for them in chat.          ##
  ##                                                 ##
  #####################################################
  Map:
    # NEW feature by Hempfest, enhances interaction with map symbols.
    enhanced: true
    enabled: true
  ###########################################################################
  ##                                                                       ##
  ## Kingdoms is a progression tracking feature with rewarding attributes  ##
  ##                                                                       ##
  ###########################################################################
  Kingdoms:
    enabled: false
    required-creation-power: 180.00
    roundtable:
      # The consistent name of the hierarchy of clan users.
      name: 'Roundtable'
      # The amount of clan power required to start the roundtable.
      required-power: 10000.00
      perms:
        name-change: 1
        invite: 2
        promote: 3
        demote: 3
        kick: 3
  ################################################
  ##                                            ##
  ## A private clan inventory with only 9 slots ##
  ##         Default clearance is 2             ##
  ##                                            ##
  ################################################
  Stashes:
    enabled: true
    clearance: 2
  ######################################################
  ##                                                  ##
  ## A good additive to kingdoms, bringing back some  ##
  ##    early clans free stuff, adds classes with     ##
  ##                  abilities.                      ##
  ##                                                  ##
  ######################################################
  Traits:
    enabled: false
    abilities:
      PICK_POCKET:
        # Add entities you dont want to have loot.
        entity-blacklist: [ "PIG", "COW", "SHEEP" ]
      FULL_STRENGTH:
        # Change the cooldown time for the full strength ability in seconds.
        cooldown: 10
      SUMMON_WOLVES:
        # Change the max amount of personal wolves allowed in a world at a single time.
        max: 12
      SELECTIVE_KILL:
        # Change the amount of damage dealt on a selective kill ability cast.
        damage: 7.0
  #######################################################
  ##                                                   ##
  ## A virtual clan vault inventory for storing items. ##
  ##            Default clearance is 1                 ##
  ##                                                   ##
  #######################################################
  Vaults:
    enabled: true
    clearance: 1
##------------------------
## -- DO NOT EDIT BELOW --
# Authors: Hempfest, ms5984
##------------------------
Version: 1.3.9


## MESSAGES.yml

#==================================================#
##  ██╗  ██╗███████╗██╗     ██████╗
##  ██║  ██║██╔════╝██║     ██╔══██╗
##  ███████║█████╗  ██║     ██████╔╝
##  ██╔══██║██╔══╝  ██║     ██╔═══╝
##  ██║  ██║███████╗███████╗██║
##  ╚═╝  ╚═╝╚══════╝╚══════╝╚═╝
# Auto-translation can only happen with the help of you guys!
# If you want the ability to simply type a command to translate to your
# desired language each update, turn in your already translated language files!
#
# Newly improved permission handling for functions in 1.3.9+
# clanspro.* = New wildcard permission for giving access to all functions (Including admin functions).
# clanspro.admin.* = New wildcard permission for giving access to all admin related functions.
# clanspro.ally.* = New wildcard permission for giving access to all alliance related functions.
# clanspro.enemy.* = New wildcard permission for giving access to all enemy related functions.
# clanspro.bank.* = New wildcard permission for giving access to all bank related functions.
# clanspro.use.* = New wildcard permission for giving access to all normal non admin related functions.
#
# Command configurations now have a {label} placeholder, make sure to use it for fluidity when using the command.
#==================================================#
Title: '&r- Command help. (&7{label} help #page&r)'
Border: '&7&m▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬'
Lines: 5
Commands:
  # Make sure users have access to the base permission "clanspro" if allotting only specific permissions.
  # When you give access to individual perms use "clanspro.your.configured.nodename"
  create:
    text: '&7|&e) &6{label} &fcreate <&7clanName&f> <&7password&f>'
    permission: 'create'
  password:
    text: '&7|&e) &6{label} &fpassword <&7newPassword&f>'
    permission: 'password'
  leave:
    text: '&7|&e) &6{label} &fleave'
    permission: 'leave'
  join:
    text: '&7|&e) &6{label} &fjoin <&7clanName&f> | Optional [password]'
    permission: 'join'
  invite:
    text: '&7|&e) &6{label} &finvite <&7playerName&f>'
    permission: 'invite'
  block:
    text: '&7|&e) &6{label} &fblock <&7playerName&f>'
    permission: 'block'
  permit:
    text: '&7|&e) &6{label} &fpermit <&7permName&f> <&7level&f>'
    permission: 'permit'
  permissions:
    text: '&7|&e) &6{label} &fpermissions'
    permission: 'permissions'
  kick:
    text: '&7|&e) &6{label} &fkick <&7playerName&f>'
    permission: 'kick'
  war:
    text: '&7|&e) &6{label} &4war'
    permission: 'war'
  forfeit:
    text: '&7|&e) &6{label} &fforfeit,surrender'
    permission: 'forfeit'
  truce:
    text: '&7|&e) &6{label} &ftruce'
    permission: 'truce'
  mode:
    text: '&7|&e) &6{label} &fmode <&apeace&f, &4war&f>'
    permission: 'mode'
  description:
    text: '&7|&e) &6{label} &fdescription <&7description&f>'
    permission: 'description'
  message:
    text: '&7|&e) &6{label} &fmessage <&7message&f>'
    permission: 'message'
  players:
    text: '&7|&e) &6{label} &fplayers <&7#page&f>'
    permission: 'players'
  bio:
    text: '&7|&e) &6{label} &fbio'
    permission: 'bio'
  chat:
    text: '&7|&e) &6{label} &fchat'
    permission: 'chat'
  color:
    text: '&7|&e) &6{label} &fcolor <&7newColor&f>'
    permission: 'color'
  info:
    text: '&7|&e) &6{label} &finfo'
    permission: 'info'
  info-other:
    text: '&7|&e) &6{label} &finfo <&7playerName/clanName&f>'
    permission: 'info.other'
  promote:
    text: '&7|&e) &6{label} &fpromote <&7playerName&f>'
    permission: 'promote'
  demote:
    text: '&7|&e) &6{label} &fdemote <&7playerName&f>'
    permission: 'demote'
  teleport:
    text: '&7|&e) &6{label} &fteleport <&7memberName&f>'
    permission: 'teleport'
  tag:
    text: '&7|&e) &6{label} &ftag <&7newTag&f>'
    permission: 'tag'
  logo:
    text: '&7|&e) &6{label} &flogo &7| &f[&eedit, apply, save, color, print, redraw&r]'
    permission: 'logo'
  friendlyfire:
    text: '&7|&e) &6{label} &ffriendlyfire'
    permission: 'friendlyfire'
  nickname:
    text: '&7|&e) &6{label} &fnickname <&7nickName&f>'
    permission: 'nickname'
  display:
    text: '&7|&e) &6{label} &fdisplay <&7nickName&f>'
    permission: 'display'
  list:
    text: '&7|&e) &6{label} &flist'
    permission: 'list'
  base:
    text: '&7|&e) &6{label} &fbase'
    permission: 'base'
  setbase:
    text: '&7|&e) &6{label} &fsetbase'
    permission: 'setbase'
  top:
    text: '&7|&e) &6{label} &ftop'
    permission: 'top'
  claim:
    text: '&7|&e) &6{label} &fclaim'
    permission: 'claim'
  unclaim:
    text: '&7|&e) &6{label} &funclaim'
    permission: 'unclaim'
  unclaimall:
    text: '&7|&e) &6{label} &funclaim all'
    permission: 'unclaim.all'
  passowner:
    text: '&7|&e) &6{label} &fpassowner <&7playerName&f>'
    permission: 'passowner'
  bank:
    text: '&7|&e) &6{label} &fbank'
    permission: 'banks.use'
  bank-balance:
    text: '&7|&e) &6{label} &fbank balance'
    permission: 'banks.use.balance'
  bank-deposit:
    text: '&7|&e) &6{label} &fbank <&adeposit&f> <&7amount&f>'
    permission: 'banks.use.deposit'
  bank-withdraw:
    text: '&7|&e) &6{label} &fbank <&cwithdraw&f> <&7amount&f>'
    permission: 'banks.use.withdraw'
  ally:
    text: '&7|&e) &6{label} &fally <&7clanName&f>'
    permission: 'ally'
  removeally:
    text: '&7|&e) &6{label} &fally <&cremove&f> <&7clanName&f>'
    permission: 'ally.remove'
  enemy:
    text: '&7|&e) &6{label} &fenemy <&7clanName&f>'
    permission: 'enemy'
  removeenemy:
    text: '&7|&e) &6{label} &fenemy <&cremove&f> <&7clanName&f>'
    permission: 'enemy.remove'
#=====================================================#
#  ██╗   ██╗ █████╗ ██╗     ██╗██████╗
#  ██║   ██║██╔══██╗██║     ██║██╔══██╗
#  ██║   ██║███████║██║     ██║██║  ██║
#  ╚██╗ ██╔╝██╔══██║██║     ██║██║  ██║
#   ╚████╔╝ ██║  ██║███████╗██║██████╔╝
#    ╚═══╝  ╚═╝  ╚═╝╚══════╝╚═╝╚═════╝
# Messages that get sent on a successful completion.
#=====================================================#
Response:
  creation: '&a&o{0} created a &f{1} &a&oclan &7{2}'
  deletion: '&c&oClan "{0}&c&o" has fallen...'
  kick-out: '&e&oPlayer "{0}" was kicked from the clan.'
  kick-in: '&4&o{0} kicked you from the clan.'
  member-join: '&a&oPlayer "{0}" joined the clan.'
  member-leave: '&c&oPlayer "{0}" left the clan.'
  clan-status: '&aThe clan status was set to {0}'
  password-change: '&b&oThe clan password has been changed to &f{0}&b&o.'
  promotion: '&a&oPlayer "{0}" was promoted.'
  demotion: '&d&oPlayer "{0}" was demoted.'
  tag-change: '&b&oThe clan name was changed to {0}'
  base-changed: '&aThe clan base location was updated.'
  base: '&eWelcome to the clan base.'
  chat: '&7&oSwitched to &a{0} &7&ochat channel.'
  neutral: '&f&oNow neutral with clan "&e{0}&f&o".'
  enemies: '&4&oNow enemies with clan &f"{0}"&4&o.'
  allies: '&a&oNow allies with clan &f"{0}"&a&o.'
  war-mode: '&4You are now in war mode.'
  nickname: '&3&oChat nickname updated to: &f{0}'
  invite-out: '&a{0} has invited {1} to the clan.'
  invite-in:
    message: '&a{0} invites you to join their clan.'
    text: '&3|&7> &3Click a button to respond. '
    accept-button:
      text: '&8[&aACCEPT&8]'
      hover: '&6Click to &aaccept &6the request from &2{0}'
    deny-button:
      text: '&8[&4DENY&8]'
      hover: '&6Click to &cdeny &6the request from &2{0}'
  member-bio: '&b&oClan bio has been updated to: &f{0}'
  peace-mode: '&f&oYou are now in peace mode.'
  pass-owner: '&d&lYou have passed ownership to user {0}'
  now-owner: '&aPlayer {0} passed ownership of the clan to you.'
  peace: '&7(&4!&7) &a&l{0} &f&lIS NOW IN PEACEFUL MODE.'
  war: '&7(&4!&7) &4&L{0} &6&lIS NOW IN &4&lWAR MODE.'
  friendly-fire-on: '&c{0} turned friendlyfire on'
  friendly-fire-off: '&a{0} turned friendlyfire off.'
  claim: '&3&oNew land was claimed @ Chunk position: &7X:&b{0} &7Z:&b{1} &3&oin world &7{2}'
  un-claim: '&c&oLand was un-claimed @ Chunk position: &7X:&b{0} &7Z:&b{1} &c&oin world &7{2}'
  un-claim-all: '&e&oAll land has been un-claimed by: &3&n{0}'
  un-claim-cooldown: '&cYou are now on a land un-claiming cooldown.'
  claim-hint: '&f[&7HINT&f] &7&oView chunk border''s in game by pressing and releasing keys F3+G.'
  claim-breach: '&7[&4CLAIM-BREACH&7] &6Clan &d&o{0} &r&o:'
  claim-higherpower: '&7[&4HIGHER-POWER&7] &d&o{0} &r&o:'
  claim-overpowered: '&7&oLand was &4over-powered&7&o @ Chunk position: &7X:&b{0} &7Z:&b{1} &3&oin world &7{2}'
  cooldown-expired: '&6&oCooldown &f[&b&o{0}&f] &6&oexpired.'
  bank-header: '&fBanks' # displays with Clans prefix prepended
  bank-greeting: '&bWelcome, {0}&b.' # {0} = Player name
  bank-greeting-hover: "&6In clan: &f{0}\n&aClick to get balance" # {0} = clan name
  bank-current-balance: "&bCurrent bank balance: &a{0}" # {0} = Balance
  bank-command-listing: '&6Commands:'
  bank-command-usage: '&6Usage:'
  bank-hover-balance: 'Get the current bank balance' #describes balance subcommand
  bank-hover-deposit: 'Deposit money into the clan bank' #describes deposit subcommand
  bank-hover-withdraw: 'Withdraw money from the clan bank' #describes withdraw subcommand
  bank-deposit-message-player: '&7You deposited &a{0} &7into the clan bank.'
  bank-withdraw-message-player: '&7You withdrew &c{0} &7from the clan bank.'
  #==========================================================================#
  #  ███╗   ██╗ ██████╗ ███╗   ██╗      ██╗   ██╗ █████╗ ██╗     ██╗██████╗
  #  ████╗  ██║██╔═══██╗████╗  ██║      ██║   ██║██╔══██╗██║     ██║██╔══██╗
  #  ██╔██╗ ██║██║   ██║██╔██╗ ██║█████╗██║   ██║███████║██║     ██║██║  ██║
  #  ██║╚██╗██║██║   ██║██║╚██╗██║╚════╝╚██╗ ██╔╝██╔══██║██║     ██║██║  ██║
  #  ██║ ╚████║╚██████╔╝██║ ╚████║       ╚████╔╝ ██║  ██║███████╗██║██████╔╝
  #  ╚═╝  ╚═══╝ ╚═════╝ ╚═╝  ╚═══╝        ╚═══╝  ╚═╝  ╚═╝╚══════╝╚═╝╚═════╝
  # Messages that get sent when something goes wrong executing something.
  #============================================================================#
  cooldown-active: '&7You can do this again in &f(&3D&f)&b %d &7: &f(&3H&f)&b %h &7: &f(&3M&f)&b %m &7: &f(&3S&f)&b %s'
  no-clan: 'You are not in a clan.'
  name-invalid: '&c&oInvalid name. Must contain only Alpha-numeric characters.'
  no-base: '&c&oYour clan doesn''t have a base set.'
  no-claims: 'Your clan has no land to unclaim. Consider obtaining some?'
  no-clearance: '&cYou do not have clan clearance.'
  no-permission: '&cYou do not have permission &4{0}'
  no-removal: '&c&oThis clan initiated you as an &4enemy. &cUnable to pardon.'
  friendly-fire: '&cYou cannot hurt allies!'
  clan-unknown: '&c{0} was not found.'
  blocked: '&c{0} has you blocked, unable to send invite.'
  clan-neutral: '&c&oYou are not enemies with this clan. Unable to overpower ally claim.'
  clan-not-ready: '&c&oThe other clan hasn''t yet agreed to a full on war.'
  player-unknown: '&cTarget {0} was not found.'
  page-unknown: '&cInvalid page number'
  command-unknown: 'Unknown sub-command use "/{0}" for help.'
  password-wrong: '&cThe password you entered was wrong.'
  password-invalid: '&c&oInvalid password. Must contain only Alpha-numeric characters.'
  claim-not-connected: '&c&oYou cannot claim here. All claims must be connected.'
  already-owned: '&cYour clan already owns this land.'
  already-occupied: '&cYou are already in a clan.'
  already-made: '&c&oA clan with this name already exists! Try another.'
  already-max: '&c&oThis player is rank &b&o{0} &c&omost powerful next to &b&l{1}'
  already-at-war: '&c&oAlready in a war.'
  hard-max-claims: '&c&oClaim hardcap reached. You have as much land as you can get!'
  clan-max-claims: '&c&oMax claim limit reached grow your clan power and size to obtain more land.'
  already-max-claims: '&c&oMax claim limit reached, contact a staff member for more info.'
  already-neutral: '&fYou are already neutral with {0}'
  already-allies: '&c&oYou are already allies with this clan. To become neutral type &7/clan ally remove {0}'
  already-enemies: '&c&oYou are already enemies with this clan. To become neutral type &7/clan enemy remove {0}'
  already-requested: '&e&oWaiting on a response from &f{0}'
  already-peace: '&cYou are already in peaceful mode.'
  already-war: '&cYou are already in war mode.'
  already-first-page: '&cYou are already on the first page.'
  already-last-page: '&cYou are on the last page.'
  already-wild: '&cThis land belongs to: &4&nWilderness&c, and is free to claim.'
  not-owner: '&cYou don''t own this land, it belongs to: {0}'
  not-enemies: '&f&oYou are not enemies with this clan.'
  not-enough: '&cYou don''t have enough money you need: &6{0}'
  too-long: '&c&oThe clan name you have chosen is too long! Max tag length reached.'
  too-weak: '&cYour clans power is too weak.'
  self-denial: '&cYou cannot use your name.'
  safe-zone: '&cYou are within range of {0}''s base, this is considered a safe zone.'
  alliance-denial: '&c&oYou cannot ally your own clan.'
  alliance-requested-in: '&a&oAlly invitation sent.'
  alliance-requested-out: '&a&oClan "&e{0}&a&o" wishes to ally, to accept &7Type &f/clan ally &6{1}'
  peaceful-deny: '&cYou cannot do this while in peaceful mode!'
  peaceful-deny-other: '&cYou cannot do this while {0} is in peaceful mode!'
  shield-deny: '&5&oYou cannot attempt anything right now.. The shield is resilient.'
  bank-deposit-error-player: '&cUnable to deposit {0}' # {0} = amount
  bank-withdraw-error-player: '&cUnable to withdraw {0}' # {0} = amount
  bank-amount: 'amount' # Displayed when prompting user for number
  bank-amount-hover: 'No amount given!' # Displayed when hovering over amount^
  bank-invalid-amount: '&cInvalid number!'
  bank-invalid-subcommand: '&cInvalid subcommand!'
  bank-no-permission-command: '&cYou do not have permission to run this command.'

  #=================================================#
  #  ██╗   ██╗███████╗ █████╗  ██████╗ ███████╗
  #  ██║   ██║██╔════╝██╔══██╗██╔════╝ ██╔════╝
  #  ██║   ██║███████╗███████║██║  ███╗█████╗
  #  ██║   ██║╚════██║██╔══██║██║   ██║██╔══╝
  #  ╚██████╔╝███████║██║  ██║╚██████╔╝███████╗
  #   ╚═════╝ ╚══════╝╚═╝  ╚═╝ ╚═════╝ ╚══════╝
  #=================================================#
  create: '&7|&e) &fInvalid usage : /clan create <clanName> <password>'
  password: '&7|&e) &fInvalid usage : /clan password <newPassword>'
  join: '&7|&e) &fInvalid usage : /clan join <clanName> <password>'
  kick: '&7|&e) &fInvalid usage : /clan kick <playerName>'
  tag: '&7|&e) &fInvalid usage : /clan tag <newTag>'
  mode: '&7|&e) &fInvalid usage : /clan mode <modeType>'
  passowner: '&7|&e) &fInvalid usage : /clan passowner <playerName>'
  nick: '&7|&e) &fInvalid usage : /clan nickname <newNickname>'
  promote: '&7|&e) &fInvalid usage : /clan promote <playerName>'
  demote: '&7|&e) &fInvalid usage : /clan demote <playerName>'
  display: '&7|&e) &fInvalid usage : /clan display <clanNickname>'
  permit: '&7|&e) &fInvalid usage : /clan permit <permission> <level>'
  ally: '&7|&e) &fInvalid usage : /clan ally <clanName>'
  enemy: '&7|&e) &fInvalid usage : /clan enemy <clanName>'
  color: '&7|&e) &fInvalid usage : /clan color <newTagColor>'
  message: '&7|&e) &fInvalid usage : /clan message <message>'
  war-usage: '&7|&e) &fInvalid usage : /clan war <clanName>'
  peace-usage: '&7|&e) &fInvalid usage : /clan peace <clanName>'
  # =================================================#
  #  ██████╗  █████╗ ███╗   ██╗██╗  ██╗███████╗
  #  ██╔══██╗██╔══██╗████╗  ██║██║ ██╔╝██╔════╝
  #  ██████╔╝███████║██╔██╗ ██║█████╔╝ ███████╗
  #  ██╔══██╗██╔══██║██║╚██╗██║██╔═██╗ ╚════██║
  #  ██████╔╝██║  ██║██║ ╚████║██║  ██╗███████║
  #  ╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═══╝╚═╝  ╚═╝╚══════╝
  # =================================================#
  bank-pretransaction-success: 'PENDING'
  bank-pretransaction-failure: 'DENIED'
  # {0} = success, {1} = name, {2} = amount, {3} = clan name
  bank-transaction-deposit-pre: 'Bank Transaction >>PRE-NotCancelled [{0}]: {1} to deposit {2} with clan {3}'
  bank-transaction-deposit-pre-cancelled: 'Bank Transaction >>PRE-Cancelled [{0}]: {1} to deposit {2} with clan {3}'
  bank-transaction-withdraw-pre: 'Bank Transaction >>PRE-NotCancelled [{0}]: {1} to withdraw {2} from clan {3}'
  bank-transaction-withdraw-pre-cancelled: 'Bank Transaction >>PRE-Cancelled [{0}]: {1} to withdraw {2} from clan {3}'

  bank-transaction-success: 'SUCCESS'
  bank-transaction-failed: 'FAILED'
  # {0} = success, {1} = name, {2} = amount, {3} = clan name
  bank-transaction-deposit: 'Bank Transaction [{0}]: {1} deposited {2} with clan {3}'
  bank-transaction-withdraw: 'Bank Transaction [{0}]: {1} withdrew {2} from clan {3}'
  # {0} = clanId
  bank-verbose-clan-id: 'clanId={0}'

#==================================#
#   ██████╗ ██╗   ██╗██╗
#  ██╔════╝ ██║   ██║██║
#  ██║  ███╗██║   ██║██║
#  ██║   ██║██║   ██║██║
#  ╚██████╔╝╚██████╔╝██║
#   ╚═════╝  ╚═════╝ ╚═╝
#==================================#
# Welcome to the brand new gui configuration section! The top section for the members screen
# shows documentation on usages. Use it to fully customize 100% of the gui to your liking!! Newly improved!
# Enable the option below to switch to the new customization format! Its highly recommended you start adjusting as
# the ability to ignore deep customization will be removed for it will be the sole provider.
deep-edit: true
menu:
  # A roster screen of members for a given clan.
  # Clan provided placeholders work here:
  # :member_list:  "Get all members of this clan in string form."
  # :member_count:  "Get the count of members for this clan"
  # :clan_name:  "Get the name of the clan."
  # :clan_color: "Get the starting color for this clan"
  # :clan_logo:  "Get the clan logo (use for lore)"
  # :clan_name_colored:  "Get the name of the clan colored"
  # :clan_nick_name:  "Get the nick name of the clan"
  # :clan_nick_name_colored:  "Get the nick name of the clan colored"
  members:
    # Change the title of the inventory.
    title: '&3&o:clan_name: members &0&l» &0{0}/{1}'
    # Change how many rows of inventory space to be used.
    # Allowed rows are: [ONE, TWO, THREE, FOUR, FIVE, SIX]
    rows: THREE
    # Change the type of the inventory.
    # Allowed types are: [SINGULAR, PAGINATED, PRINTABLE]
    type: PAGINATED
    # Set this menu's unique identifier, this option is optional but without it the menu cannot cache itself.
    id: 'ClansPro::clan_name:-members'
    # Setup an optional filler item for blank slots. (Comment out or remove to not use)
    filler:
      name: ' '
      locked: true
      type: stone
    # Set up an optional border item to use. (Comment out or remove to not use)
    border:
      name: ' '
      locked: true
      type: glasspane
    # This section is optional as its only required for use with PAGINATED inventory types. Customize the inventory space into further depth.
    # Associate provided placeholders work here:
    # :member_name:  "Get the associates name"
    # :member_bio:  "Get the associates personal biography"
    # :member_balance:  "Get the associates money balance"
    # :member_nick_name:  "Get the associates nickname otherwise returning their normal name"
    # :member_nick_name_colored:  "Get the associates nickname otherwise returning their normal name, all wrapped in the color of their clan"
    # :member_rank_full:  "Get the associates rank in full"
    # :member_rank_wordless:  "Get the associates rank symbol"
    # :member_list:  "Get all members of this associates clan in string form."
    # :member_count:  "Get the count of members for this associates clan"
    # :clan_name:  "Get the name of the clan for this associate."
    # :clan_name_colored:  "Get the name of the clan for this associate colored"
    # :clan_logo:  "Get the clan logo (use for lore)"
    # :clan_nick_name:  "Get the nick name of the clan for this associate"
    # :clan_nick_name_colored:  "Get the nick name of the clan for this associate colored"
    # Normal placeholders work here aswell.
    pagination:
      # This area lets you customize the name & lore for each given paginated element using custom provided placeholders.
      name: '&6Member: :member_nick_name_colored:'
      lore: [ "&f&m,----------", "Click for info on :member_nick_name_colored:.", "&f&m----------" ]
      # This is optional, it will send the user a message when an item is clicked. (Uncomment to use)
      ##message: '<:color1:>This is what a gradient color looks like</:color2:>>'
      # Change the appearance of the item for the UI. This value can either be a valid base64 string, minecraft material or registered labyrinth skull item.
      # If you use a playerhead or skullitem where associate or player translations occur it will magically replace the steve head with the relative skinned head.
      type: playerhead
      # Change the slot of the item, -1 = no specific slot. (Does nothing for paginated)
      ##slot: -1
      # Changes the max amount of items that can be displayed per page (Uncomment to change, may add more pages)
      ##limit: 5
      # Change whether or not the user can remove the item.
      locked: true
      # Force close the inventory when the user clicks an item? (Uncomment to use)
      #close: true
      # With this option you can either open another registered menu using its menu id or make the user execute a command
      open: '/c gui :member_name:'
      # Here's the reflection magic, define method names to pull results for custom placeholders on known objects.
      # --------------------------------------------
      # Clans Pro Example:
      #
      # Clan clan = instance;
      # Clan.Color palette = clan.getPalette();
      #
      # The above text is what the api usage would look like but this stuff lets you act like your doing it using bukkit like '.' node separation.
      #
      #      Now to pull colors from the palette that you could use below in an allowed circumstance;
      #        getPalette.toGradient.getStart (Starting hex)
      #        getPalette.toGradient.getEnd (Ending hex)
      #
      # Labyrinth DefaultColor Example:
      #
      # DefaultColor color = DefaultColor.MANGO;
      # String name = color.getName();
      #
      #      Now to pull colors codes directly you could use the already configured section below.
      #
      # Following basic common sense and wiki available api knowledge you have access to many results.
      replacements:
        ':member_kd:': getKD
        ':clan_starting_color:': getClan.getPalette.getStart
      # Setup navigation buttons here
      navigation:
        next:
          name: '&cNext'
          slot: 26
          locked: true
          type: enderpearl
          lore: [ "&f&oClick to go to the next page." ]
        exit:
          name: '&cExit'
          slot: 22
          locked: true
          open: 'ClansPro:Roster'
          type: enderpearl
          lore: [ "&f&oClick to escape." ]
        previous:
          name: '&cBack'
          slot: 18
          locked: true
          type: enderpearl
          lore: [ "&f&oClick to go back a page." ]
    # Add additional items to your menu here. Works on any menu type (Uncomment to use)
    ##items:
      #'&6Example Extra Item &f[&7&k420&f]':
        #slot: 10
        #locked: true
        #close: true
        #type: goldingot
        #open: /shop
        #lore: [ "&f&oWaddup du" ]
          # Optionally add enchantments to your item, unsafe enchantments allowed. (Uncomment to use)
          # Allowed enchantments are: [PROTECTION_ENVIRONMENTAL, PROTECTION_FIRE, PROTECTION_FALL, PROTECTION_EXPLOSIONS, PROTECTION_PROJECTILE,
          # OXYGEN, WATER_WORKER, THORNS, DEPTH_STRIDER, FROST_WALKER, BINDING_CURSE, DAMAGE_ALL, DAMAGE_UNDEAD, DAMAGE_ARTHROPODS, KNOCKBACK,
          # LOOT_BONUS_MOBS, SWEEPING_EDGE, DIG_SPEED, SILK_TOUCH, DURABILITY, LOOT_BONUS_BLOCKS, ARROW_DAMAGE, ARROW_KNOCKBACK, ARROW_FIRE,
          # ARROW_INFINITE, LUCK, LURE, LOYALTY, IMPALING, RIPTIDE, CHANNELING, MULTISHOT, QUICK_CHARGE, PIERCING, MENDING, VANISHING_CURSE, SOUL_SPEED]
        #enchantments:
          #ARROW_DAMAGE: 3
  # A roster screen of all registered clans.
  roster:
    title: '&3&oComplete Roster &0&l» &0{0}/{1}'
    rows: THREE
    type: PAGINATED
    id: 'ClansPro:Roster'
    # =======================
    filler:
      name: ' '
      locked: true
      type: stone
    border:
      name: ' '
      locked: true
      type: glasspane
    # =======================
    # Clan provided placeholders work here:
    # :member_list:  "Get all members of this clan in string form."
    # :member_count:  "Get the count of members for this clan"
    # :clan_name:  "Get the name of the clan."
    # :clan_color: "Get the starting color for this clan"
    # :clan_logo:  "Get the clan logo (use for lore)"
    # :clan_name_colored:  "Get the name of the clan colored"
    # :clan_nick_name:  "Get the nick name of the clan"
    # :clan_nick_name_colored:  "Get the nick name of the clan colored"
    pagination:
      name: '&6Clan: :clan_color::clan_name:'
      lore: [ "&f&m,----------", "Click for members.", "&f&m----------" ]
      type: clan
      locked: true
      open: 'ClansPro::clan_name:-members'
      # =========================
      replacements:
        ':clan_money:': getBalanceDouble
      # =========================
      navigation:
        next:
          name: '&cNext'
          slot: 26
          locked: true
          type: enderpearl
          lore: [ "&f&oClick to go to the next page." ]
        exit:
          name: '&cExit'
          slot: 22
          locked: true
          open: 'ClansPro:Roster:Select'
          type: enderpearl
          lore: [ "&f&oClick to escape." ]
        previous:
          name: '&cBack'
          slot: 18
          locked: true
          type: enderpearl
          lore: [ "&f&oClick to go back a page." ]
  # A roster screen of all registered clans ordered by most power.
  roster-top:
    title: '&3&oTop Clans &0&l» &0{0}/{1}'
    rows: THREE
    type: PAGINATED
    id: 'ClansPro:Roster:Top'
    # =======================
    filler:
      name: ' '
      locked: true
      type: stone
    border:
      name: ' '
      locked: true
      type: glasspane
    # =======================
    # Clan provided placeholders work here:
    # :member_list:  "Get all members of this clan in string form."
    # :member_count:  "Get the count of members for this clan"
    # :clan_name:  "Get the name of the clan."
    # :clan_color: "Get the starting color for this clan"
    # :clan_logo:  "Get the clan logo (use for lore)"
    # :clan_name_colored:  "Get the name of the clan colored"
    # :clan_nick_name:  "Get the nick name of the clan"
    # :clan_nick_name_colored:  "Get the nick name of the clan colored"
    pagination:
      name: '&6Clan: :clan_color::clan_name:'
      lore: [ "&f&m,----------", "Click for members.", "&f&m----------" ]
      type: clan
      locked: true
      open: 'ClansPro::clan_name:-members'
      # =========================
      replacements:
        ':clan_money:': getBalanceDouble
      # =========================
      navigation:
        next:
          name: '&cNext'
          slot: 26
          locked: true
          type: enderpearl
          lore: [ "&f&oClick to go to the next page." ]
        exit:
          name: '&cExit'
          slot: 22
          locked: true
          open: 'ClansPro:Roster:Select'
          type: enderpearl
          lore: [ "&f&oClick to escape." ]
        previous:
          name: '&cBack'
          slot: 18
          locked: true
          type: enderpearl
          lore: [ "&f&oClick to go back a page." ]
  # A roster type selection screen.
  roster-select:
    title: '&3Select'
    rows: ONE
    type: SINGULAR
    id: 'ClansPro:Roster:Select'
    filler:
      name: ' '
      locked: true
      type: ironbars
    items:
      '&7[&6Leaderboard&7]':
        slot: 3
        locked: true
        type: goldblock
        open: 'ClansPro:Roster:Top'
      '&cBack':
        slot: 4
        locked: true
        type: barrier
        open: '/clan'
        lore: ["&cClick to go back a step."]
      '&7[&bRoster&7]':
        slot: 5
        locked: true
        type: clan
        open: 'ClansPro:Roster'
  # A clan associates gui screen. Normal placeholders work here as-well.
  # Associate provided placeholders work here:
  # :member_name:  "Get the associates name"
  # :member_bio:  "Get the associates personal biography"
  # :member_balance:  "Get the associates money balance"
  # :member_nick_name:  "Get the associates nickname otherwise returning their normal name"
  # :member_nick_name_colored:  "Get the associates nickname otherwise returning their normal name, all wrapped in the color of their clan"
  # :member_rank_full:  "Get the associates rank in full"
  # :member_rank_wordless:  "Get the associates rank symbol"
  # :member_list:  "Get all members of this associates clan in string form."
  # :member_count:  "Get the count of members for this associates clan"
  # :clan_name:  "Get the name of the clan for this associate."
  # :clan_name_colored:  "Get the name of the clan for this associate colored"
  # :clan_nick_name:  "Get the nick name of the clan for this associate"
  # :clan_logo:  "Get the clan logo (use for lore)"
  # :clan_nick_name_colored:  "Get the nick name of the clan for this associate colored"
  # Normal placeholders work here aswell.
  member:
    # An optional menu, to use this for this menu use '/c prompt :member_name:' in your open statement.
    # Associate provided placeholders work here as-well.
    message:
      title: 'Message :member_name:'
      type: PRINTABLE
      # anvil menus work a tiny bit differently as there is less to customize.
      item:
        name: ' '
        locked: true
        open: '/tell %player_name% :message:'
        close: true
        type: paper
    title: '%player_name% member info:'
    rows: THREE
    type: SINGULAR
    filler:
      name: ' '
      locked: true
      type: glasspane
    items:
      '&6Click to teleport':
        slot: 4
        open: '/c tp :member_name:'
        locked: true
        type: playerhead
        lore: [ "&f:member_bio:", "- :member_name:" ]
      '&6K/D':
        slot: 10
        locked: true
        type: diamondsword
        lore: [ "&f:member_kd:"]
      '&6Clan':
        slot: 13
        locked: true
        type: ironchestplate
        lore: [ "&f:clan_name:" ]
      '&6Rank':
        slot: 16
        locked: true
        type: goldenpickaxe
        lore: [ "&f:member_rank_full:" ]
      '&cBack':
        slot: 19
        locked: true
        type: barrier
        open: 'ClansPro::clan_name:-members'
        lore: [ "&c&oClick to go back a step." ]
      '&9Message':
        slot: 22
        locked: true
        type: book
        open: '/c prompt :member_name:'
        lore: [ "&c&oClick to message me." ]
  # This is the home menu for all the gui. Typing just /clan with no arguments in game leads you here.
  # Normal placeholders work here.
  home:
    # This is an optional sub menu for this menu to use it simply call '/clan bank gui' in your open statement.
    # Associate provided placeholders work here:
    # :member_name:  "Get the associates name"
    # :member_bio:  "Get the associates personal biography"
    # :member_balance:  "Get the associates money balance"
    # :member_nick_name:  "Get the associates nickname otherwise returning their normal name"
    # :member_nick_name_colored:  "Get the associates nickname otherwise returning their normal name, all wrapped in the color of their clan"
    # :member_rank_full:  "Get the associates rank in full"
    # :member_rank_wordless:  "Get the associates rank symbol"
    # :member_list:  "Get all members of this associates clan in string form."
    # :member_count:  "Get the count of members for this associates clan"
    # :clan_name:  "Get the name of the clan for this associate."
    # :clan_name_colored:  "Get the name of the clan for this associate colored"
    # :clan_logo:  "Get the clan logo (use for lore)"
    # :clan_nick_name:  "Get the nick name of the clan for this associate"
    # :clan_nick_name_colored:  "Get the nick name of the clan for this associate colored"
    # Normal placeholders work here aswell.
    bank:
      title: '&6:clan_name: Bank options'
      rows: THREE
      type: SINGULAR
      filler:
        name: ' '
        locked: true
        type: glasspane
      items:
        '&a+5':
          slot: 10
          lore: ["&fDeposit 5 dollars"]
          locked: true
          close: true
          type: goldingot
          open: '/clan bank deposit 5'
        '&a+10':
          slot: 12
          lore: [ "&fDeposit 10 dollars" ]
          locked: true
          close: true
          type: goldingot
          open: '/clan bank deposit 10'
        '&a+100':
          slot: 14
          lore: [ "&fDeposit 100 dollars" ]
          locked: true
          close: true
          type: goldingot
          open: '/clan bank deposit 100'
        '&a+500':
          slot: 16
          lore: [ "&fDeposit 500 dollars" ]
          locked: true
          close: true
          type: goldingot
          open: '/clan bank deposit 500'
    # This is a default sub menu it allows users to control their allies and enemies through gui.
    # Associate provided placeholders work here:
    # :member_name:  "Get the associates name"
    # :member_bio:  "Get the associates personal biography"
    # :member_balance:  "Get the associates money balance"
    # :member_nick_name:  "Get the associates nickname otherwise returning their normal name"
    # :member_nick_name_colored:  "Get the associates nickname otherwise returning their normal name, all wrapped in the color of their clan"
    # :member_rank_full:  "Get the associates rank in full"
    # :member_rank_wordless:  "Get the associates rank symbol"
    # :member_list:  "Get all members of this associates clan in string form."
    # :member_count:  "Get the count of members for this associates clan"
    # :clan_name:  "Get the name of the clan for this associate."
    # :clan_name_colored:  "Get the name of the clan for this associate colored"
    # :clan_nick_name:  "Get the nick name of the clan for this associate"
    # :clan_logo:  "Get the clan logo (use for lore)"
    # :clan_nick_name_colored:  "Get the nick name of the clan for this associate colored"
    # Normal placeholders work here aswell.
    relations:
      # A sub menu for this menu that lists all enemy clans a user has. (/c relations enemies)
      # Clan provided placeholders work here:
      # :member_list:  "Get all members of this clan in string form."
      # :member_count:  "Get the count of members for this clan"
      # :clan_name:  "Get the name of the clan."
      # :clan_color: "Get the starting color for this clan"
      # :clan_logo:  "Get the clan logo (use for lore)"
      # :clan_name_colored:  "Get the name of the clan colored"
      # :clan_nick_name:  "Get the nick name of the clan"
      # :clan_nick_name_colored:  "Get the nick name of the clan colored"
      enemy-list:
        title: '&cEnemies'
        rows: THREE
        type: PAGINATED
        border:
          name: ' '
          locked: true
          type: stone
        filler:
          name: ' '
          locked: true
          type: glasspane
        pagination:
          name: '&cClan: :clan_color::clan_name:'
          lore: [ "&f&m,----------", "Click for members.", "&f&m----------" ]
          type: clan
          locked: true
          open: 'ClansPro::clan_name:-members'
          # =========================
          replacements:
            ':clan_money:': getBalanceDouble
          # =========================
          navigation:
            next:
              name: '&cNext'
              slot: 26
              locked: true
              type: enderpearl
              lore: [ "&f&oClick to go to the next page." ]
            exit:
              name: '&cExit'
              slot: 22
              locked: true
              open: '/clan relations'
              type: enderpearl
              lore: [ "&f&oClick to escape." ]
            previous:
              name: '&cBack'
              slot: 18
              locked: true
              type: enderpearl
              lore: [ "&f&oClick to go back a page." ]
      # A sub menu for this menu that lets the user attempt to rival a specified clan. (/c relations enemies add)
      # Clan provided placeholders work here:
      # :member_list:  "Get all members of this clan in string form."
      # :member_count:  "Get the count of members for this clan"
      # :clan_name:  "Get the name of the clan."
      # :clan_color: "Get the starting color for this clan"
      # :clan_logo:  "Get the clan logo (use for lore)"
      # :clan_name_colored:  "Get the name of the clan colored"
      # :clan_nick_name:  "Get the nick name of the clan"
      # :clan_nick_name_colored:  "Get the nick name of the clan colored"
      enemy-add:
        title: '&cAdd new enemy'
        rows: THREE
        type: PAGINATED
        border:
          name: ' '
          locked: true
          type: stone
        filler:
          name: ' '
          locked: true
          type: glasspane
        pagination:
          name: '&cClan: :clan_color::clan_name:'
          lore: [ "&f&m,----------", "Click to rival.", "&f&m----------" ]
          type: clan
          locked: true
          open: '/c enemy :clan_name:'
          # =========================
          replacements:
            ':clan_money:': getBalanceDouble
          # =========================
          navigation:
            next:
              name: '&cNext'
              slot: 26
              locked: true
              type: enderpearl
              lore: [ "&f&oClick to go to the next page." ]
            exit:
              name: '&cExit'
              slot: 22
              locked: true
              open: '/clan relations'
              type: enderpearl
              lore: [ "&f&oClick to escape." ]
            previous:
              name: '&cBack'
              slot: 18
              locked: true
              type: enderpearl
              lore: [ "&f&oClick to go back a page." ]
      # A sub menu for this menu that lets the user attempt to neutralize a rivalry. (/c relations enemies remove)
      # Clan provided placeholders work here:
      # :member_list:  "Get all members of this clan in string form."
      # :member_count:  "Get the count of members for this clan"
      # :clan_name:  "Get the name of the clan."
      # :clan_color: "Get the starting color for this clan"
      # :clan_logo:  "Get the clan logo (use for lore)"
      # :clan_name_colored:  "Get the name of the clan colored"
      # :clan_nick_name:  "Get the nick name of the clan"
      # :clan_nick_name_colored:  "Get the nick name of the clan colored"
      enemy-remove:
        title: '&cNeutralize enemy'
        rows: THREE
        type: PAGINATED
        border:
          name: ' '
          locked: true
          type: stone
        filler:
          name: ' '
          locked: true
          type: glasspane
        pagination:
          name: '&eClan: :clan_color::clan_name:'
          lore: [ "&f&m,----------", "Click to un-rival.", "&f&m----------" ]
          type: clan
          locked: true
          open: '/c enemy remove :clan_name:'
          # =========================
          replacements:
            ':clan_money:': getBalanceDouble
          # =========================
          navigation:
            next:
              name: '&cNext'
              slot: 26
              locked: true
              type: enderpearl
              lore: [ "&f&oClick to go to the next page." ]
            exit:
              name: '&cExit'
              slot: 22
              locked: true
              open: '/clan relations'
              type: enderpearl
              lore: [ "&f&oClick to escape." ]
            previous:
              name: '&cBack'
              slot: 18
              locked: true
              type: enderpearl
              lore: [ "&f&oClick to go back a page." ]
      # A sub menu for this menu that lists all ally clans a user has. (/c relations allies)
      # Clan provided placeholders work here:
      # :member_list:  "Get all members of this clan in string form."
      # :member_count:  "Get the count of members for this clan"
      # :clan_name:  "Get the name of the clan."
      # :clan_color: "Get the starting color for this clan"
      # :clan_logo:  "Get the clan logo (use for lore)"
      # :clan_name_colored:  "Get the name of the clan colored"
      # :clan_nick_name:  "Get the nick name of the clan"
      # :clan_nick_name_colored:  "Get the nick name of the clan colored"
      ally-list:
        title: '&aAllies'
        rows: THREE
        type: PAGINATED
        border:
          name: ' '
          locked: true
          type: stone
        filler:
          name: ' '
          locked: true
          type: glasspane
        pagination:
          name: '&aClan: :clan_color::clan_name:'
          lore: [ "&f&m,----------", "Click for members.", "&f&m----------" ]
          type: clan
          locked: true
          open: 'ClansPro::clan_name:-members'
          # =========================
          replacements:
            ':clan_money:': getBalanceDouble
          # =========================
          navigation:
            next:
              name: '&cNext'
              slot: 26
              locked: true
              type: enderpearl
              lore: [ "&f&oClick to go to the next page." ]
            exit:
              name: '&cExit'
              slot: 22
              locked: true
              open: '/clan relations'
              type: enderpearl
              lore: [ "&f&oClick to escape." ]
            previous:
              name: '&cBack'
              slot: 18
              locked: true
              type: enderpearl
              lore: [ "&f&oClick to go back a page." ]
      # A sub menu for this menu that lets the user request alliance with a specified clan. (/c relations allies add)
      # Clan provided placeholders work here:
      # :member_list:  "Get all members of this clan in string form."
      # :member_count:  "Get the count of members for this clan"
      # :clan_name:  "Get the name of the clan."
      # :clan_color: "Get the starting color for this clan"
      # :clan_logo:  "Get the clan logo (use for lore)"
      # :clan_name_colored:  "Get the name of the clan colored"
      # :clan_nick_name:  "Get the nick name of the clan"
      # :clan_nick_name_colored:  "Get the nick name of the clan colored"
      ally-add:
        title: '&aAdd new ally'
        rows: THREE
        type: PAGINATED
        border:
          name: ' '
          locked: true
          type: stone
        filler:
          name: ' '
          locked: true
          type: glasspane
        pagination:
          name: '&fClan: :clan_color::clan_name:'
          lore: [ "&f&m,----------", "Click to ally.", "&f&m----------" ]
          type: clan
          locked: true
          open: '/c ally :clan_name:'
          # =========================
          replacements:
            ':clan_money:': getBalanceDouble
          # =========================
          navigation:
            next:
              name: '&cNext'
              slot: 26
              locked: true
              type: enderpearl
              lore: [ "&f&oClick to go to the next page." ]
            exit:
              name: '&cExit'
              slot: 22
              locked: true
              open: '/clan relations'
              type: enderpearl
              lore: [ "&f&oClick to escape." ]
            previous:
              name: '&cBack'
              slot: 18
              locked: true
              type: enderpearl
              lore: [ "&f&oClick to go back a page." ]
      # A sub menu for this menu that lets the user neutralize an alliance with a specified clan. (/c relations allies remove)
      # Clan provided placeholders work here:
      # :member_list:  "Get all members of this clan in string form."
      # :member_count:  "Get the count of members for this clan"
      # :clan_name:  "Get the name of the clan."
      # :clan_color: "Get the starting color for this clan"
      # :clan_logo:  "Get the clan logo (use for lore)"
      # :clan_name_colored:  "Get the name of the clan colored"
      # :clan_nick_name:  "Get the nick name of the clan"
      # :clan_nick_name_colored:  "Get the nick name of the clan colored"
      ally-remove:
        title: '&aNeutralize ally'
        rows: THREE
        type: PAGINATED
        border:
          name: ' '
          locked: true
          type: stone
        filler:
          name: ' '
          locked: true
          type: glasspane
        pagination:
          name: '&eClan: :clan_color::clan_name:'
          lore: [ "&f&m,----------", "Click to remove ally.", "&f&m----------" ]
          type: clan
          locked: true
          open: '/c ally remove :clan_name:'
          # =========================
          replacements:
            ':clan_money:': getBalanceDouble
          # =========================
          navigation:
            next:
              name: '&cNext'
              slot: 26
              locked: true
              type: enderpearl
              lore: [ "&f&oClick to go to the next page." ]
            exit:
              name: '&cExit'
              slot: 22
              locked: true
              open: '/clan relations'
              type: enderpearl
              lore: [ "&f&oClick to escape." ]
            previous:
              name: '&cBack'
              slot: 18
              locked: true
              type: enderpearl
              lore: [ "&f&oClick to go back a page." ]
      title: '&d&oRelations'
      rows: THREE
      type: SINGULAR
      items:
        '&aAllies':
          slot: 9
          locked: true
          type: book
          open: '/c relations allies'
          enchantments:
            ARROW_DAMAGE: 2
          flags: ["HIDE_ENCHANTS"]
        '&aAlly +':
          slot: 11
          locked: true
          type: anvil
          open: '/c relations allies add'
          enchantments:
            ARROW_DAMAGE: 2
          flags: [ "HIDE_ENCHANTS" ]
        '&cAlly -':
          slot: 12
          locked: true
          type: anvil
          open: '/c relations allies remove'
          enchantments:
            ARROW_DAMAGE: 2
          flags: [ "HIDE_ENCHANTS" ]
        '&cBack':
          slot: 13
          locked: true
          type: barrier
          open: '/clan'
        '&cEnemy +':
          slot: 14
          locked: true
          type: anvil
          open: '/c relations enemies add'
          enchantments:
            ARROW_DAMAGE: 2
          flags: [ "HIDE_ENCHANTS" ]
        '&eEnemy -':
          slot: 15
          locked: true
          type: anvil
          open: '/c relations enemies remove'
          enchantments:
            ARROW_DAMAGE: 2
          flags: [ "HIDE_ENCHANTS" ]
        '&cEnemies':
          slot: 17
          locked: true
          type: book
          open: '/c relations enemies'
          enchantments:
            ARROW_DAMAGE: 2
          flags: [ "HIDE_ENCHANTS" ]
    title: 'Hello %player_name%'
    rows: SIX
    type: SINGULAR
    id: 'ClansPro:Home'
    border:
      name: ''
      locked: true
      type: glasspane
    items:
      '&9Ask a question':
        slot: 10
        locked: true
        open: '/c ask'
        type: bone
        lore: [ "&fAsk a plugin related question." ]
      '&6Clan Roster':
        slot: 13
        locked: true
        open: 'ClansPro:Roster:Select'
        type: goldblock
        lore: [ "&fView the clan roster." ]
      '&eCommands':
        slot: 16
        locked: true
        open: '/clan help'
        close: true
        type: commandblock
        lore: [ "&fView all clan commands." ]
      '&eMy Info':
        slot: 20
        locked: true
        open: '/clan gui %player_name%'
        close: true
        type: glasspane
        lore: [ "&fView your clan info." ]
      '&6Bank Options':
        slot: 22
        locked: true
        open: '/clan bank gui'
        close: true
        type: goldingot
        lore: [ "&fView clan bank options." ]
      '&9Clan Relations':
        slot: 24
        locked: true
        open: '/clan relations'
        close: true
        type: anvil
        lore: [ "&fView your clan info." ]
      '&eClan Vault':
        slot: 31
        locked: true
        open: '/clan vault'
        close: true
        type: chest
        lore: [ "&fView your clan vault." ]
      '&bClan Chat':
        slot: 40
        locked: true
        open: '/clan chat'
        close: true
        type: paper
        lore: [ "&fChange your clan chat." ]

# The section below will soon be removed as it's replaced with the configuration above.
# MENU-SIZES: ONE, TWO, THREE, FOUR, FIVE, SIX
pagination-size: THREE
menu-format:
  home-screen:
    clan_list_button:
      title: '&6Clan Roster'
      lore:
        - '▬▬▬▬▬▬▬▬▬▬▬▬▬▬'
        - '&eView clans'
        - '▬▬▬▬▬▬▬▬▬▬▬▬▬▬'
      destination: 'clan list'
    my_info_button:
      title: '&fMy Info'
      lore:
        - '▬▬▬▬▬▬▬▬▬▬▬▬▬'
        - '&bView info'
        - '▬▬▬▬▬▬▬▬▬▬▬▬▬'
      destination: 'clan info {0}' # 0 = Player name
    clan_commands_button:
      title: '&eCommands'
      lore:
        - '▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬'
        - '&3View commands'
        - '▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬'
      destination: 'clan help'
    clan_question_button:
      title: '&9Ask a question'
      lore:
        - '▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬'
        - '&fAsk a question, get an answer.'
        - '▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬'
      destination: 'N/A'
    clan_relations_button:
      title: '&9Clan relations'
      lore:
        - '▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬'
        - '&dView clan relations.'
        - '▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬'
      destination: 'N/A'
    clan_vault_button:
      title: '&4Clan vault'
      lore:
        - '▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬'
        - '&cView the clan vault'
        - '▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬'
      destination: 'clan vault'
    clan_chat_button:
      title: '&3Clan chat'
      lore:
        - '▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬'
        - '&bSwitch clan chat channels'
        - '▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬'
      destination: 'clan chat'

menu-items:
  # Setup custom heads from the "heads.data" file.
  navigate_left: Left_Button
  navigate_right: Right_Button
  home-screen-list: goldblock
  home-screen-info: glasspane
  home-screen-relations: bucket
  home-screen-question: bone
  home-screen-vault: chest
  home-screen-chat: paper
  home-screen-commands: commandblock
  background-theme: Clan
  back: barrier
  top-list: goldblock
  roster-list: paper
  clan: Clan
  player: playerhead

menu-titles:
  home-screen: '&6Welcome to clans {0}! &0&l»'
  top-list: '&3&oTop clans &0&l» &0{0}/{1}'
  roster-list: '&3&oComplete Roster &0&l» &0{0}/{1}'
  member-list: 'Members &0&l»'
  # {0} = Clan Associate
  member-information: '{0}''s &3&oclan information &0&l»'
  list-types: '&3&oView &0&l»'

menu-categories:
  top-list: '&7[&6Leaderboard&7]'
  roster-list: '&7[&bRoster&7]'
  # {0} = Clan color
  # {1} = Clan Name
  # {2} = Clan ID Short
  clan: '&6&lName: {0}{1} {0}(&3#{0}{2})'

gui-navigation:
  back: '&eClick to: &cgo back.'
  left: 'Click to go left'
  right: 'Click to go right'

```