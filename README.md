I'm Keith Gulbro, an engineering leader in Boulder, Colorado. I studied accounting at Iowa State, then taught myself to code and never went back.

Most of what I build starts the same way. The existing option wasn't quite what I wanted, so I made my own.

- [Outdoors](https://theoutdoorsapp.com) is a trip planner for trails, parks, and campgrounds across the US.
- [Nomad Adjacent](https://nomadadjacent.com) is a marketplace for tiny homes, vans, cabins, and ADUs.
- [MN Fair Guide](https://mnfairguide.com) is a guide to the Minnesota State Fair.
- [Bankroll](https://apps.apple.com/us/app/bankroll-blackjack-practice/id6763960557) is a blackjack practice app.

I've used Laravel since 2017. Lately I've been moving some of my own work onto Laravel for Rust, and I wrote about that in [Nine Years on Laravel PHP. Time to Knock the Rust Off.](https://keithgulbro.com/writing/time-to-knock-the-rust-off) More of my writing is on [keithgulbro.com](https://keithgulbro.com/writing).

### Upstream

A few fixes I've had merged:

- Laravel for Rust: [ping a shared Redis connection after the process was suspended](https://github.com/laravel/rust-framework/pull/1064), and pass the connection's root certificate to [pg_dump and psql](https://github.com/laravel/rust-framework/pull/1078) and to [mysqldump and mysql](https://github.com/laravel/rust-framework/pull/1084).
- Spatie's Rust packages: [resolve media disks at runtime](https://github.com/spatie/laravel-medialibrary-rust/pull/49), [skip the PDF cache when its lifetime is zero](https://github.com/spatie/laravel-pdf-rust/pull/30), and [match global and team roles by name](https://github.com/spatie/laravel-permission-rust/pull/33).
- [delta](https://github.com/dandavison/delta/pull/2463): stop treating `--word-diff=none` as a word diff.
- Smaller ones in [oxidize-for-laravel](https://github.com/jakub-lipinski/oxidize-for-laravel/pull/5) and [laravel-cashier](https://github.com/rivervo/laravel-cashier/pull/4).

I'm also on [LinkedIn](https://www.linkedin.com/in/keithgulbro).
