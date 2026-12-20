# Rukho AI · Instagram Assistant

A Georgian-language Instagram assistant built in n8n. The workflow groups incoming messages, waits for a pause in the conversation and gives the account owner time to reply personally.

[Open the n8n workflow](rukho-ai-workflow.json)

## How replies work

```mermaid
flowchart TD
  S[Every minute] --> C[Fetch conversations]
  C --> P[Select pending conversations]
  P --> G[Draft a Georgian reply with Gemini]
  G --> M[Send Instagram reply] --> R[Record sent IDs]
  W[Incoming webhook] --> V[Check signature] --> A[Acknowledge event]
  A -->|Valid| E[Extract incoming text]
  T[Local test chat] --> B[Test chat assistant]
```

**The scheduled branch can send real Instagram replies automatically.** The webhook branch verifies and extracts messages. It ends there, so the same event does not directly trigger a second send. The local chat branch has its own prompt and model and does not send Instagram messages.

## Conversation rules

- The poll requests up to 25 conversations and 10 recent messages per conversation. The template does not paginate.
- It ignores messages from before the first polling run, messages at least 24 hours old, known sent IDs and messages from the account itself.
- Eligible incoming messages are grouped in time order. The latest one must be at least five minutes old.
- A manual owner reply starts a 15-minute pause. Messages during that window are excluded from later processing.
- Workflow static data tracks replies. Concurrent runs, state resets or an interrupted send can cause duplicates.

## Configure a private test copy

1. Import [rukho-ai-workflow.json](rukho-ai-workflow.json) into n8n. Leave the schedule inactive. Use **Test Chat Assistant** first with a Gemini credential and a test question in Georgian.
2. Use a test Instagram account with the appropriate Meta app permissions. Select your own Bearer Auth credential in both Instagram HTTP nodes. Check the Graph API version and endpoint compatibility for your app.
3. Replace `YOUR_INSTAGRAM_ACCOUNT_ID` in both URLs and **Select Pending Conversations**. Replace both occurrences of `your_instagram_username` with the lowercase username.
4. For webhook testing, configure the same local path placeholder for the GET and POST triggers. Set your verification value in **Check Verification Token** and configure **Compute Event HMAC** with the app secret through secure local configuration, SHA-256, lowercase hexadecimal output and the original raw request bytes. Check that the Code node can use Node's crypto module. Keep secrets out of Git.
5. Test subscription verification and signed event handling before exposing any endpoint. Check that invalid requests are rejected. Confirm that the workflow does not respond to the owner's own messages.
6. Test only with consenting participants. Review data use and platform messaging rules before enabling the schedule. Avoid retaining personal message content in execution logs.

## Example

A visitor asks “დღეს მუშაობთ?” and adds “რომელ საათამდე?” two minutes later. Once the five-minute quiet period has passed, both messages can be passed to the model together. The model has no verified opening-hours database, so review the prompt and provide trusted business facts before using this for customer service.

This is a configuration template. Credentials, live account identifiers and real conversations are excluded.
