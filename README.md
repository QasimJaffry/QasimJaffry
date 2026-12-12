# Qasim Hassan

React Native and Next.js developer in Lahore, about six years in. Open to remote senior roles.

Most of my work is the part of an app that has to keep working after launch: subscriptions that grant and take away access correctly, offline sync that doesn't lose data, sign-in that works on both platforms, and upgrading old React Native codebases. These days a lot of it is AI features too, mostly making sure the model's output is checked before a user sees it.

[Portfolio](https://qasimjaffry.github.io/qasim-portfolio/) · [LinkedIn](https://linkedin.com/in/qasim-hassan-02871a171) · [Upwork](https://www.upwork.com/freelancers/~011828438344ce4299) · qhassan1214@gmail.com

## Apps I've shipped

- [Agenticly](https://agenticly.app): AI research assistant for stocks and crypto, 10K+ on [Google Play](https://play.google.com/store/apps/details?id=computer.star.agenticly). Team project at Stars Computer where I did most of the engineering, including scheduled agents and the Stripe and RevenueCat billing
- Kitty Nip: 10K+ on [Google Play](https://play.google.com/store/apps/details?id=computer.star.kittynip). I've maintained it since 2023: sign-in, subscriptions, receipt validation on the server, and the upgrade to React Native 0.79
- [Innerverse](https://play.google.com/store/apps/details?id=innerverse.app): mood journal drawn as a galaxy in Skia. All mine, from design to the Play release
- [BugMapper](https://bugmapper.com.tr/): field app for greenhouse pest scouting that works with no signal, with an offline SQLite queue that syncs later
- [Safe Deal](https://play.google.com/store/apps/details?id=com.safedeal.navigator): joined an existing codebase in 2024, moved its state to Zustand, reworked data fetching with React Query and fixed a navigation loop

Client code is private, so those link to the live apps.

## Side projects (code here, no users yet)

- [breakwater](https://github.com/QasimJaffry/breakwater): tells you which old app versions an API change will break, using the fields real installs actually read
- [verified-analyst](https://github.com/QasimJaffry/verified-analyst): an AI analyst that has to back every number with a SQL result, or it doesn't get to answer
- [idk-check](https://github.com/QasimJaffry/idk-check): fails CI when a support bot makes things up, or refuses questions it could answer. Innerverse uses its judge to test Mira, the on-device assistant
- [museum-of-your-stuff](https://github.com/QasimJaffry/museum-of-your-stuff): photograph your stuff and an AI curator writes its museum label

## Things I learned the hard way

- Only the server should be able to say who's paid. In Innerverse the premium flag is written by a RevenueCat webhook, and the Firestore rules block the app from touching it.
- Save offline first, sync later. In BugMapper every count and photo goes into a local queue you can see, so losing signal in a greenhouse loses nothing.
- Check Play Store receipts yourself instead of trusting the app.

React Native, Expo, Skia, TypeScript, Next.js, Firebase, Supabase, Postgres, Stripe, RevenueCat, GitHub Actions
