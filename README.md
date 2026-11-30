# Lienguard-aws-project
LienGuard is a UPI Layer-3 freeze firewall with an AWS S3 WORM evidence vault. Evaluate pre-payment freeze risks (buyer/payer mismatch, split payments), SHA-256 hash and lock trade proof (UTR, invoice, goods) in S3 Object Lock, and verify disputed UTRs to generate bank/officer dossiers for faster account unfreezing.  
BUILD SUMMARY:
LienGuard: a UPI "Layer-3 freeze" firewall with an AWS S3 WORM evidence vault, hosted on Netlify.

Module
Inputs
Action
1. Pre-payment risk check
Buyer name, UPI payer name, amount, split-payment option
Evaluate freeze risk
2. Evidence lock
UTR, merchant, buyer, payer, amount, invoice ID, goods/service
Generate SHA-256 hash and lock in S3 WORM
3. Officer/bank verification
Disputed UTR
Verify against vault and generate dossier

Flow: check the payer → lock the trade proof → verify it during a dispute and support unfreezing.

Not verified: I read only the page text. I didn't submit the forms or inspect the code, so the risk logic, backend, database, hashing and S3 Object Lock are untested, even though the page shows an "S3 Object Lock • Live" label.

Check before submitting

• The URL says linguard, but the product is LienGuard. If unintended, rename the Netlify site and update the link in your slides.
• Run all three modules with one sample UTR, and confirm in the AWS console that the object has a retention lock.
• The frontend is on Netlify. If the hackathon requires AWS hosting, consider AWS Amplify or S3 with CloudFront.

For a fuller summary covering architecture and tech stack, share your code or list the AWS services you used.
