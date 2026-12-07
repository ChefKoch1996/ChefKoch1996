### Notes from a daily FaceOnLive user

I build onboarding flows for a small fintech team. Most of my week goes into wiring FaceOnLive into web and mobile signup. The user takes a selfie, photographs an ID, and the API returns a result our backend acts on.

### What I use most

- Document checks for passports, national IDs, driver licences and residence permits
- Liveness, which rejects a photo of a photo and screen replays
- Face match between the selfie and the portrait on the document
- AML, PEP and sanctions screening in the same onboarding step

### Where it needs a human

Very old documents fail more often. Glare, cropped photos and dim rooms cause most of my retries. Identical twins are a known weak spot. So I keep manual review in the loop and never auto-approve borderline cases.

### Other tools

I have read the docs for Onfido, Sumsub and Veriff while comparing. I stay with FaceOnLive because the SDK was straightforward to integrate and the checks come from one provider.

The product I work with: FaceOnLive

[FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=profile&utm_campaign=ChefKoch1996)