```text
--------------------------------------------------------------------------
             *                                      *                     
   .                                 .                                .   
                 -      .  //.\         \         /-\           .         
              //-#\       /..%.\  -\  /-.\      //...\   -\   /-\         
         //-\/:::##\  /\//:::%##//:#//::##\ /-\/::::%#-//## //:##\ /-\\   
   /--\-/:::#::::###-/:#:::::%##:::#::::###/::#:::::%#:::##/:::###/::##\  
--/:::#:::::#::::%%#:::#:::--%%%:::%::::%%#:::#:::--%%:::%%::::%%#:::###\-
::::::%::---%----%%%::-%-----/##|--%----%%%:--%-----%%---%%:---%%%:--%%%##
------%-----%/##|%%%---%---/==##|--%----%%%-/##|----%%---%%----%%%---%%%%%
           /==##|         /:::##|         /==##|          /##|            
          /:::##|       /=====##|        /:::##|        /==##|        /#| 
        /=====##|      /------##|       /====##|       /:::##|      /==#| 
       /------##|    /::::::::##|     /------##|     /=====##|     /:::#| 
     /::::::::##|   /=========##|   /::::::::##|    /------##|    /====#| 
   /==========##| /-----------##|  /=========##|  /::::::::##|  /------#| 
  /-----------##|/------------##| /----------##| /=========##|/::::::::#| 
_________________________________________________________________________ 
                                                                          
-....-....-....-....-....-....-....-....-....-....-....-....-....-....-...
 ^^^  ^^  ^^^   ^^  ^^^   ^^  ^^^  ^^  ^^^   ^^  ^^^   ^^  ^^^  ^^  ^^^ ^ 
 ^ ^   ^   ^    ^   ^ ^    ^   ^   ^   ^ ^    ^   ^    ^   ^ ^   ^   ^  ^ 
                                                                          
--------------------------------------------------------------------------
KEITH GULBRO  //  BOULDER, CO  40.0150° N  105.2705° W  ·  5,430 FT
```

I'm Keith Gulbro, an engineering leader in Boulder, Colorado. I studied accounting at Iowa State, then taught myself to code and never went back.

Most of what I build starts the same way. The existing option wasn't quite what I wanted, so I made my own.

## Built

- [Outdoors](https://theoutdoorsapp.com) — Trip planner for trails, parks, and campgrounds across all 50 states.
- [Nomad Adjacent](https://nomadadjacent.com) — Marketplace for tiny homes, vans, cabins, and ADUs.
- [MN Fair Guide](https://mnfairguide.com) — Guide to the Minnesota State Fair.
- [OSRS Mate](https://keithgulbro.com/projects/tools-for-old-school-runescape) — Hiscores, GE prices, quest guides, and combat calc for Old School RuneScape. iOS and Android.
- [Bankroll](https://apps.apple.com/us/app/bankroll-blackjack-practice/id6763960557) — Blackjack practice app.

## Writing

I've used Laravel since 2017. Lately I've been moving some of my own work onto Laravel for Rust.

- [Nine Years on Laravel PHP. Time to Knock the Rust Off.](https://keithgulbro.com/writing/time-to-knock-the-rust-off)
- [How I Actually Work With Agents](https://keithgulbro.com/writing/how-i-actually-work-with-agents)
- [Anybody Can Build an App Now](https://keithgulbro.com/writing/anybody-can-build-an-app-now)
- [Christmas in Varrock, and a Holiday Tribute in OSRS Mate](https://keithgulbro.com/writing/christmas-in-varrock-and-in-osrs-mate)

The rest of the journal is at [keithgulbro.com/writing](https://keithgulbro.com/writing).

## Upstream

A few fixes I've had merged:

- Laravel for Rust: [ping a shared Redis connection after the process was suspended](https://github.com/laravel/rust-framework/pull/1064), and pass the connection's root certificate to [pg_dump and psql](https://github.com/laravel/rust-framework/pull/1078) and to [mysqldump and mysql](https://github.com/laravel/rust-framework/pull/1084).
- Spatie's Rust packages: [resolve media disks at runtime](https://github.com/spatie/laravel-medialibrary-rust/pull/49), [skip the PDF cache when its lifetime is zero](https://github.com/spatie/laravel-pdf-rust/pull/30), and [match global and team roles by name](https://github.com/spatie/laravel-permission-rust/pull/33).
- [delta](https://github.com/dandavison/delta/pull/2463): stop treating `--word-diff=none` as a word diff.
- Smaller ones in [oxidize-for-laravel](https://github.com/jakub-lipinski/oxidize-for-laravel/pull/5) and [laravel-cashier](https://github.com/rivervo/laravel-cashier/pull/4).

---

[keithgulbro.com](https://keithgulbro.com)  ·  [LinkedIn](https://www.linkedin.com/in/keithgulbro)  ·  [Instagram](https://www.instagram.com/keithgulbro)
