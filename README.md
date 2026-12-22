# Payment recovery scheduler

This public repository contains only a generic scheduled HTTP job. The portal application and all student/payment records remain private. No credentials are stored in source control.

Configure the PAYMENT_RECOVERY_URL repository variable and the PAYMENT_RECOVERY_SECRET Actions secret, then set PAYMENT_RECOVERY_ENABLED=true. The job requests authenticated recovery every five minutes and can be dispatched manually. Standard public GitHub-hosted runners do not consume private-repository runner allowances. GitHub can delay scheduled jobs; signed Paystack webhooks remain the immediate payment-confirmation path.
