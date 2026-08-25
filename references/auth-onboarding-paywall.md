# Auth, Onboarding, and Paywalls

The three screens users hit before they've decided whether they like the app. These are also where restraint is hardest and most valuable — every one of them tempts you into illustration, gradient, and length.

The rule across all three: **big apps make these short and plain.** ChatGPT's onboarding is a few screens. X's sign-in is a stack of buttons. Neither has a hero illustration. They earn trust by getting out of the way.

Several items here are App Store review requirements, not preferences. They're marked.

## Auth

### Structure

**Sign-in options first, not a form.** The screen opens with a stack of buttons — Apple, Google, then Continue with email. An email/password form as the primary path costs conversion and asks for effort before the app has proven anything.

```
        [ wordmark or icon ]

        [  Sign in with Apple  ]     ← inverted fill
        [  Continue with Google ]    ← outlined
        [  Continue with email  ]    ← outlined

        Already have an account? Log in

     By continuing you agree to our
     Terms of Service and Privacy Policy
```

- Wordmark or app icon centered in the upper third. No hero illustration
- Buttons full-width, 50pt tall, 12pt radius, stacked with 12pt gaps
- One headline at most. "Log in or sign up" is sufficient. No paragraph explaining what the app does — they installed it
- Legal text in Caption, `textSecondary`, at the bottom, with the two links tappable
- One screen. Not a flow

### Requirements

- **Sign in with Apple is mandatory if you offer any third-party sign-in** (App Store Guideline 4.8). Offering Google without Apple gets the app rejected. It goes first in the stack
- Use the official `SignInWithAppleButton` / `expo-apple-authentication` button. It has required proportions and a required wordmark; a custom-drawn version is a rejection
- **Never require account creation for functionality that doesn't need it** (Guideline 5.1.1). Let people see the app first where possible
- Account deletion must be available in-app if account creation is (Guideline 5.1.1v)

### Email path

Prefer a one-time code or magic link over a password. Fewer fields, no reset flow to build, no password manager friction.

If you do use passwords:
- One password field, never a confirmation field — show a reveal toggle instead
- `textContentType(.newPassword)` / `.password` so the keychain offers to save and fill. Autofill failing is friction users blame on the app
- Validate on blur, not per keystroke
- The submit button stays enabled and explains what's wrong on tap, rather than sitting disabled with no explanation

### Styling

All monochrome. Sign in with Apple is black-on-white or white-on-black by definition, which is why this style fits the house palette exactly. Google's button keeps its required mark but the container stays neutral.

## Onboarding

### The default is: don't

Most apps don't need onboarding. If the interface is legible, three screens of explanation are three screens between the user and the thing they downloaded.

Build it only when there's a real gap — a permission you need, a preference that materially changes the app, or a concept that isn't visible in the UI.

### If you build it

**Three screens maximum.** ChatGPT uses a handful of short screens and then drops you into a conversation. Not six illustrated slides with a carousel.

- **Skippable from the first screen.** A visible Skip in the top-right. Not hidden, not delayed
- **Value, not features.** What they'll be able to do, not what the app contains
- **One idea per screen**, one line of body text, one illustration at most — and no illustration is a valid choice
- Page dots for position. Swipe *and* a Continue button, since some users won't try swiping
- Continue is the inverted primary button; Skip is plain text

**Ask for permissions in context, never upfront.** A notification prompt on screen two, before the user has any reason to want notifications, gets denied — and iOS gives you exactly one chance. Ask when the user does something notifications would help with, and precede the system prompt with your own screen explaining why, so a "no" costs your soft prompt rather than the real one.

If onboarding collects preferences, they must actually change something. A survey whose answers go nowhere is a tax.

## Paywalls

### Order

**Value before price, on one screen.** Show what they get, then what it costs. Reversing this is why paywalls get dismissed unread.

```
              ✕                        ← always visible

        Upgrade to [Name]

        ✓  benefit one
        ✓  benefit two
        ✓  benefit three
        ✓  benefit four

     ┌─────────────────────────────┐
     │ Annual        $59.99/yr     │  ← preselected
     │ Save 40%      $5.00/mo      │
     └─────────────────────────────┘
     ┌─────────────────────────────┐
     │ Monthly       $9.99/mo      │
     └─────────────────────────────┘

        [    Continue    ]           ← inverted fill

   Restore  ·  Terms  ·  Privacy
```

- **Four to six benefits**, one line each, with a check or SF Symbol. Not a feature matrix
- **Two plans.** Three is the most that stays scannable; one removes the comparison that makes annual look good
- Annual preselected with the saving shown as both a percentage and a monthly-equivalent price
- Selected plan indicated by border and fill weight, not color — this is one of the few places the accent is also acceptable
- Continue is the inverted primary. If a trial exists, the button says what happens: "Start 7-day free trial"

### Requirements

These are App Store review items and rejections are common:

- **Close button always visible**, from the moment the screen appears. No delay, no tiny grey X. Hiding it is a rejection
- **Restore Purchases** must be present and functional (Guideline 3.1.1)
- **Terms of Use and Privacy Policy** links on the paywall itself
- Price, billing period, and renewal terms stated plainly before purchase. For trials: length, what happens at the end, and the price it converts to
- No countdown timers, fake scarcity, or pre-checked add-ons. These are explicitly rejected and they damage trust with the users who do notice

### Restraint

X's subscription screen works because it's a plain list of what you get and a price. No gradient, no crown iconography, no "MOST POPULAR" starbursts.

Monochrome applies here too. A paywall that suddenly introduces purple gradients when the rest of the app is black and white reads as a different app, and specifically as the part of the app that wants money.

Placement matters more than design: a paywall shown after the user has hit a limit they understand converts far better than one shown on launch.
