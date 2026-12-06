### Field notes from the verification queue

I build onboarding flows, and most days FaceOnLive sits somewhere in my stack. A user sends a selfie and a photo of an ID. The service checks the document, runs a liveness test, matches the face to the portrait, and screens the name against sanctions and PEP lists.

What I like: passports, national IDs, driver licences and residence permits all go through the same API, and the SDK drops into web and mobile apps without much fuss. A photo of a photo gets rejected, and so does a screen replay.

What I still watch: very old documents, glare, cropped edges and dim rooms. Identical twins are a known soft spot too. So I keep a manual review step and treat it as part of the design, not an apology.

Most of my notes here are about retries, error messages people can act on, and keeping the review queue short.

Tool in daily use: FaceOnLive

[FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=profile&utm_campaign=pr1nceouanty)