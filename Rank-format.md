This is the format ranks should be in rankups.yml (version 3.5-beta).

     # at the very top is the name of the configuration section
     # this is used as the "next" rank for the rank just before this one, if any 
     a:
       # the name of the rank in your permissions system
       rank: 'a'
       # the name of the configuration section of the next rank
       # NOT the name of the rank (however, they can be the same)
       next: 'b' 
       # see https://github.com/okx-code/Rankup3/wiki/Requirements
       requirements:
         - 'world world'
         - 'money 2'
       # optional, defaults to "all", which requires all requires to match    
       operation: all
       # custom messages
       # copy the path from messages.yml
       rankup:
         requirements-not-met: 'You need to be in the ''world''  world and have $2 to rankup'

Bare necessity with a money requirement, no comments:

    a:
      rank: 'a'
      next: 'b'
      requirements:
        - 'money 0'