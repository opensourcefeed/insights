---
layout: post
title: "Email deliverability 101 for developers building a SaaS"
categories: [tutorial, tools, open-source, linux]
tags: [email-deliverability, saas, spf, dkim, dmarc, postfix, mailpit, self-hosted]
description: "Learn how email deliverability works for SaaS apps: SPF, DKIM and DMARC, list hygiene, separate mail streams, reputation checks and testing with Mailpit."
---

**You** have spent the last few weeks building a SaaS application. Authentication works, payments are configured, and the application is running on a Linux server somewhere in a European data centre. You share the URL with a few friends to get their feedback. Within minutes, someone tells you they haven't received the verification email.

You check the application logs. The email was sent successfully. Your email service provider reports the same thing. A few minutes later, your friend finds it in the spam folder.

This is usually how developers get acquainted with email deliverability.

For a SaaS application, email is part of the software itself. A missing password reset email can lock a paying customer out of their account. An undelivered invitation can prevent an entire team from using your application. These problems can occur even when every line of your application code works as intended.

## What Is Email Deliverability?

Email delivery refers to whether the recipient's mail server accepts a message. Deliverability concerns where that message ends up once the server accepts it.

Suppose your application sends 1,000 emails and the receiving servers accept 990 of them. Your email service provider reports a delivery rate of 99%. However, if 200 of those messages end up in spam folders, your users have a rather different experience.

Mail servers consider several factors when deciding what to do with incoming messages. These include the reputation of the sending IP address, the domain's authentication records, previous spam complaints and the contents of the message.

A newly registered domain presents an additional challenge. Mailbox providers have very little historical information about it. Your first few weeks of sending email help establish that history.

## Should You Run Your Own Mail Server?

If you are comfortable managing a Linux server, setting up Postfix to send application emails might sound like a reasonable weekend project. Most distributions include it in their official repositories, and there is plenty of documentation available.

Getting Postfix to send an email is fairly straightforward. Maintaining a mail server that Gmail, Outlook and Yahoo consistently accept mail from requires considerably more work.

Some hosting providers restrict outbound connections on port 25. Others assign IP addresses that previously belonged to customers who used them to send unsolicited email. You will also need to configure reverse DNS, manage delivery queues, process bounced messages and monitor the reputation of your IP address.

For a small SaaS application, using an external SMTP relay is generally the easier option. You can continue hosting the application, database and background workers on your own infrastructure while handing outgoing mail to a dedicated provider.

Developers who prefer open source software can also look at Postal, a self-hosted mail delivery platform, or listmonk for managing newsletters and mailing lists.

## Get Your DNS Records Right

Before sending emails from your domain, you should become familiar with three authentication mechanisms known as SPF, DKIM and DMARC.

**SPF (Sender Policy Framework)** allows you to specify which servers are authorised to send email using your domain as the envelope sender. This information is published as a TXT record in your DNS configuration.

**DKIM (DomainKeys Identified Mail)** adds a digital signature to outgoing messages. The receiving server retrieves a public key from your DNS records and uses it to verify the signature.

**DMARC (Domain-based Message Authentication, Reporting and Conformance)** allows domain owners to publish instructions for handling messages that fail authentication and alignment checks. It can also provide reports showing which services are sending email on behalf of your domain.

A common mistake occurs when developers add a second email provider to an existing setup. They copy the new provider's SPF record into their DNS dashboard without checking whether one already exists. Publishing multiple SPF records for the same hostname can cause authentication errors.

Google's sender guidelines require SPF or DKIM for all senders to personal Gmail accounts. Higher-volume senders face additional requirements, including SPF, DKIM and DMARC. Configuring all three while your application is still small saves you the trouble of revisiting the setup later.

## Pay Attention to the Email Addresses You Collect

A surprisingly common source of delivery problems is the registration form.

People misspell their email addresses. Automated scripts create accounts using randomly generated addresses. Some users enter temporary email addresses to try a product without receiving follow-up messages.

If your application automatically sends a welcome email, three onboarding emails and a trial expiry reminder to every new registration, a single invalid address can generate several unnecessary delivery attempts.

Basic syntax validation helps, although an address can be perfectly valid in appearance and still point to a mailbox that does not exist.

Developers considering an email verification service can refer to the EmailValidly [email verification leaderboard](https://www.emailvalidly.com/leaderboard), which compares nine providers using a reported test involving 100,000 email addresses. The comparison also includes the cost of verifying different list sizes and shows how providers classify catch-all and unknown addresses. The results measure how many addresses each provider classified as valid, which is a separate question from actual inbox placement.

Regardless of which service you choose, give users an easy way to correct their email address after registration. Someone who accidentally types gmial.com should be able to fix the mistake without creating another account.

## Keep Transactional and Marketing Emails Separate

A password reset email and a monthly product newsletter serve very different purposes. The person requesting a password reset expects to receive it within seconds. The same person may have little interest in reading about your latest release.

One practical approach is to use separate subdomains for each type of communication.

For example, mail.example.com could handle account verification, invoices and password resets, while news.example.com handles newsletters and product announcements.

This arrangement makes it easier to investigate delivery problems and manage sending activity independently. It also provides some separation between the reputations of your different email streams, although mailbox providers may still associate them with the parent domain.

Your application should also respect these differences. A customer who unsubscribes from a newsletter should continue receiving password resets and billing receipts.

## Monitor Your Domain and IP Reputation

If emails suddenly start bouncing after several months of normal operation, check the rejection messages returned by the receiving servers.

Services such as [Spamhaus](https://www.spamhaus.org) maintain blocklists covering IP addresses and domains associated with spam, compromised infrastructure and other suspicious activity. Its reputation checker allows you to look up a domain or IP address and investigate an existing listing.

If you are using a shared SMTP service, the sending IP address may belong to your provider. In that case, contact their support team with the relevant rejection message and timestamp.

You should also configure your application to process bounce notifications. When a receiving server confirms that a mailbox does not exist, stop sending automated emails to that address. Temporary failures, such as a full mailbox or an unavailable mail server, can be retried later.

## Test Your Emails Before Going Live

An excellent open source utility for local email testing is Mailpit. It runs as a small SMTP server and provides a web interface where developers can inspect messages generated by their applications.

Mailpit is available as a standalone binary and a Docker image. By default, it listens on port 1025 for SMTP connections and provides its web interface on port 8025. You can inspect HTML messages, plain text alternatives, attachments and headers without sending anything to an actual customer.

Once you move to production, create test accounts using several mailbox providers. Complete the registration process, request a password reset, invite another user and generate a billing receipt.

Then try the same thing on your phone.

You might discover that a verification button disappears in dark mode, a password reset link points to localhost, or an email takes eight minutes to arrive because a background worker runs too infrequently.

These are relatively inexpensive problems to fix before launch. They become considerably more frustrating when your first paying customer is waiting on the other end.
