# github_automation
Automatically accept all github collabortation invitations as part of WM9QF coursework submission


## Setup

1. Open Personal Access Tokens

Go to: GitHub → Personal Access TokensSelect Tokens (classic) → Generate new token → Generate new token (classic).

2. Configure the token

- Note: Auto Accept Collab Invitations
- Expiration: Choose an appropriate expiry (e.g. 90 days).
- Scopes: Tick only repo:invite Access to repository invitations.

3. Generate and copy

Click Generate token at the bottom.
Copy the token immediately. GitHub won't show you the full token again.

4. Add it to your repository

Go back to your github-automation repository:

Settings → Secrets and variables → Actions → New repository secret

Enter:
Field	Value
Name	ACTIONS
Secret	Paste your new token
Click Add secret.

## Running

Will run automatically at midnight, to trigger manually.

1. Open your github-automation repository.
2. Go to Actions.
3. Select Auto Accept Collabs on the left.
4. Click Run