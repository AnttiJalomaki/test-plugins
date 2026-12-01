# Customization

## Themes and appearance

### React peer dependencies for `@clerk/ui`

`@clerk/ui` 1.2.4 declares `react` and `react-dom` as peer dependencies. Make compatible versions of both available when installing the UI package directly.

### Scoped themes and theme precedence

Install `@clerk/ui` and import themes from `@clerk/ui/themes`. Pass them in `appearance.theme`, where the last theme in an array wins on overlapping styles. Use `appearance.signIn` on the provider to style every sign-in instance, or pass `appearance` directly to a single `<SignIn />`.

```tsx
import { ClerkProvider } from '@clerk/nextjs'
import { dark, neobrutalism } from '@clerk/ui/themes'

export function AuthProvider({ children }: { children: React.ReactNode }) {
  return (
    <ClerkProvider appearance={{ signIn: { theme: [dark, neobrutalism] } }}>
      {children}
    </ClerkProvider>
  )
}
```

### Default theme color mode

The default theme starts in light mode. Set `color-scheme: light dark` on `:root` to follow the system preference, or set `color-scheme: dark` on the selector your app uses for dark mode.

### Layout and branding options

Set `appearance.options` for component layout. Social buttons default to the top and use `blockButton` with fewer than three providers and `iconButton` otherwise. Optional form fields are hidden by default. `logoImageUrl` overrides the Dashboard logo, and `logoLinkUrl` overrides the Dashboard Home URL.

```tsx
<SignIn appearance={{
  options: { socialButtonsPlacement: 'bottom', showOptionalFields: true, logoPlacement: 'outside' },
}} />
```

### Appearance variable migrations

Use `colorForeground` in place of `colorText`, `colorPrimaryForeground` in place of `colorTextOnPrimaryBackground`, and `colorMutedForeground` in place of `colorTextSecondary`. Use `colorInputForeground`, `colorInput`, and `spacing` in place of `colorInputText`, `colorInputBackground`, and `spacingUnit`. The variables also have kebab-case CSS equivalents such as `--clerk-color-foreground`. `fontSize` accepts a CSS size or a scale with `xs`, `sm`, `md`, `lg`, and `xl` keys, while `fontWeight` uses `normal`, `medium`, `semibold`, and `bold`.

### Stable element styling hooks

Inspect the element and use a class before the lock icon in its class list, such as `.cl-formButtonPrimary`. The corresponding `appearance.elements.formButtonPrimary` key accepts a class string, including an imported CSS module class, or a style object with nested selectors such as `'&:hover'`. Set `appearance.theme` to the literal `'simple'` for a base with fewer built-in styles.

### Tailwind v4 cascade and shadcn theme

Set `appearance.cssLayerName` to `'clerk'` and declare the layer before Tailwind's components and utilities. To match shadcn/ui, also set `appearance.theme` to `shadcn` from `@clerk/ui/themes` and import the theme CSS so its utility styles are included. With Tailwind v3, map the shadcn tokens through `appearance.variables`.

```css
@layer theme, base, clerk, components, utilities;
@import 'tailwindcss';
@import '@clerk/ui/themes/shadcn.css';
```

### Native iOS theming

Apply `ClerkTheme` through the SwiftUI environment on the root view or on a specific auth view. Set `fonts: .init(fontFamily: "...")` for a family-wide override or supply individual Dynamic Type styles. Use Asset Catalog colors with light and dark variants for adaptive brand colors.

```swift
AuthView()
  .environment(\.clerkTheme, ClerkTheme(
    colors: .init(primary: .purple),
    design: .init(borderRadius: 12.0)
  ))
```

## Localization and delivery templates

### Localized component copy and errors

Pass a locale object from `@clerk/localizations` (for example `frFR`) or your own overrides to the experimental `localization` prop on the provider, or to `clerk.load({ localization })` in vanilla JavaScript. The hosted Account Portal stays in English. Use keys from the English locale file and preserve placeholders such as `{{applicationName}}` when overriding a string that uses them.

```tsx
<ClerkProvider localization={{
  formButtonPrimary: 'Continue to your account',
  unstable__errors: { not_allowed_access: 'Use an approved work email address.' },
}}>
  {children}
</ClerkProvider>
```

### Per-template email and SMS delivery

Turn off **Delivered by Clerk** on a template and handle `emails.created` for email or `sms.created` for SMS to deliver it yourself. Custom SMS wording requires self-delivery. Email templates let you edit the subject, From local part (default `noreply`), and optional Reply-To local part on your domain. Template fields use Handlebars and expose values such as `{{app.name}}` and `{{invitation.public_metadata}}`.

## Clerk Elements compatibility and flows

### Clerk Elements compatibility and routing

The `@clerk/elements` beta supports sign-in and sign-up on Next.js App Router with Clerk Core 2. Set TypeScript's `moduleResolution` to `"bundler"` and use client pages on optional catch-all routes such as `app/sign-in/[[...sign-in]]/page.tsx`. The flow roots from `@clerk/elements/sign-in` and `@clerk/elements/sign-up` default to path routing. Set `routing="virtual"` on the root for a modal.

### Elements flow steps and strategies

Use `start` to create the attempt and `verifications` to render a `Strategy` for each verification method the instance supports. Sign-up uses `continue` to collect missing required fields, for example after social sign-up. In sign-in, `<SignIn.Action navigate="choose-strategy">` opens the alternative-method step, where `SupportedStrategy` switches to the selected method.

```tsx
'use client'

import * as Clerk from '@clerk/elements/common'
import * as SignIn from '@clerk/elements/sign-in'

export default function SignInPage() {
  return (
    <SignIn.Root>
      <SignIn.Step name="start">
        <Clerk.Field name="identifier">
          <Clerk.Label>Email</Clerk.Label>
          <Clerk.Input />
          <Clerk.FieldError />
        </Clerk.Field>
        <SignIn.Action submit>Continue</SignIn.Action>
      </SignIn.Step>
      <SignIn.Step name="verifications">
        <SignIn.Strategy name="email_code">
          <Clerk.Field name="code">
            <Clerk.Label>Email code</Clerk.Label>
            <Clerk.Input />
            <Clerk.FieldError />
          </Clerk.Field>
          <SignIn.Action submit>Verify</SignIn.Action>
        </SignIn.Strategy>
      </SignIn.Step>
    </SignIn.Root>
  )
}
```

### Elements password reset

From the password strategy, navigate to `forgot-password` with `<SignIn.Action navigate="forgot-password">`. Use `<SignIn.SupportedStrategy name="reset_password_email_code">` there to send a code, and handle it with the matching strategy in `verifications`. After the code is verified, collect `password` and `confirmPassword` in `reset-password`. Use `reset_password_phone_code` for an SMS reset when enabled.

### Elements field visibility and validation

`<Clerk.Field>` hides optional and already-filled required fields by default. Set `alwaysShow` to keep a field visible. Use `<Clerk.Input type="password" validatePassword />` to validate as the user types, then read `{ state, message, codes }` from the `<Clerk.FieldState>` render callback.

### Elements OTP and resend controls

A `code` field defaults its input to `type="otp"`, with six numeric digits and auto-submit off. Set `autoSubmit` explicitly or use `render={({ value, status }) => ...}` to display separate digit slots. Use `<SignIn.Action resend fallback={({ resendableAfter }) => <span>{resendableAfter}s</span>}>` to display a countdown until a code can be resent. The same props work on `SignUp.Action`.

### Elements loading and error rendering

`<Clerk.Loading>` passes a boolean to its render callback and defaults to the current step inside a step or global loading outside one. Set `scope="provider:google"` for a specific connection. Inside the flow, use `<Clerk.GlobalError />` for non-field errors and `<Clerk.FieldError />` for field errors. Both accept a render callback receiving `{ message, code }`.

### Elements passkey entry points

Use `<Clerk.Input autoComplete="webauthn" />` in the sign-in flow to attempt browser passkey autofill. Use `<SignIn.Passkey>` in the `start` step to open the passkey picker and create an attempt when the user selects a credential.

### Elements sign-up CAPTCHA

Place `<SignUp.Captcha />` inside `<SignUp.Step name="start">`. To choose its container, use `<SignUp.Captcha asChild><aside /></SignUp.Captcha>` with a self-closing child.

## Menus and profile extensions

### User button menu items

Nest `UserButton.Action` and `UserButton.Link` under `UserButton.MenuItems`. An action can call `onClick` or open a profile modal page with an `open` value matching the page's `url`. Use `href` on a menu link and plain actions with labels `signOut` and `manageAccount` to place the built-in entries in the desired order.

```tsx
<UserButton>
  <UserButton.MenuItems>
    <UserButton.Action label="signOut" />
    <UserButton.Action label="Help" labelIcon={<span>?</span>} open="help" />
    <UserButton.Action label="manageAccount" />
  </UserButton.MenuItems>
  <UserButton.UserProfilePage label="Help" labelIcon={<span>?</span>} url="help">
    <p>Contact support for help with your account.</p>
  </UserButton.UserProfilePage>
</UserButton>
```

### Profile navigation extensions

Use `UserProfile.Page` and `UserProfile.Link` on a dedicated profile, or `UserButton.UserProfilePage` and `UserButton.UserProfileLink` in the modal. Organization profiles use the corresponding `OrganizationProfile` or `OrganizationSwitcher` children. Reorder built-in pages with label-only page entries using `account` and `security` or `members` and `general`. The first entry must be a page.

### Vanilla JavaScript profile pages and menu callbacks

Pass a `customPages` array to `clerk.mountUserProfile()` or `clerk.mountOrganizationProfile()` in the JavaScript SDK. React-based SDKs configure profile pages through component composition.

Pass `customMenuItems` to `mountUserButton()` with an `onClick` action or an `href` link, and use `mountIcon` and `unmountIcon` callbacks for the icon. In `customPages`, a page uses `mount` and `unmount` callbacks for its content, while a link supplies its destination in `url` and omits the content callbacks.

## shadcn registry

### shadcn CLI registry for Next.js

`npx shadcn@latest add @clerk/nextjs-quickstart` installs the themed provider and layout, catch-all sign-in and sign-up pages, middleware, and an auth header. Run the same command with `@clerk/nextjs-sign-in-page`, `@clerk/nextjs-sign-up-page`, `@clerk/nextjs-waitlist-page`, `@clerk/nextjs-clerk-provider`, or `@clerk/nextjs-middleware` to install an individual item.
