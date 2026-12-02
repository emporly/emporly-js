# @emporly/emporly-js

TypeScript SDK for the Emporly Online Store API: a typed client for every endpoint, customer session management, cart helpers, SSE streaming, live channel subscriptions, and the embedded sign-in, checkout and shopper action frames.

## Install

```bash
npm install @emporly/emporly-js
```

## Tokens

Every website has two tokens, both in Developer, Online Store API in the vendor panel:

- The publishable token (`emp_pk_...`) is safe in web pages. Use it in the browser and for the frames.
- The private token (`emp_sk_os_...`) must never be used in a browser. Keep it on your server. The SDK refuses to run with a private token in a browser, and the frames refuse anything but a publishable token.

## Browser usage

Use the publishable token with `localStorage` persistence for the shopper session and the guest cart:

```ts
import {
    EmporlyError,
    createAccountFrame,
    createCartHelper,
    createCustomerSession,
    createLocalStorage,
    createOnlineStoreClient,
    createTransport,
} from '@emporly/emporly-js';

const token = 'emp_pk_...';
const apiBase = 'https://{emporly-host}/api';
const storage = createLocalStorage();

const session = createCustomerSession({ storage, token });
const transport = createTransport({
    token,
    apiBase,
    customerSession: session,
});

const api = createOnlineStoreClient(transport);
const cart = createCartHelper({ transport, storage, token });

try {
    const products = await api.products.list({ per_page: 12 });
    const updatedCart = await cart.addLine({
        product_id: products.data[0].id,
        quantity: 1,
    });

    console.log(products.data.length, updatedCart.lines.length);
} catch (error) {
    if (error instanceof EmporlyError) {
        console.error(error.status, error.code, error.message, error.errors);
    }
}

const account = createAccountFrame({
    token,
    apiBase,
    transport,
    session,
    cart,
});

const signIn = account.mount('#emporly-sign-in', {
    mode: 'login',
    appearance: { theme: 'auto' },
    onSignedIn: (signedIn) => {
        console.log('Signed in:', signedIn.customer?.email);
        signIn.unmount();
    },
});
```

Signing in through the frame stores the session and merges the guest cart into the shopper's account.

## Checkout frame

`create()` starts a checkout session for the stored cart; `mount()` shows it in your page. When the order is paid, the stored cart is cleared.

```ts
import {
    createCartHelper,
    createCheckoutFrame,
    createLocalStorage,
    createTransport,
} from '@emporly/emporly-js';

const token = 'emp_pk_...';
const apiBase = 'https://{emporly-host}/api';
const storage = createLocalStorage();
const transport = createTransport({ token, apiBase });
const cart = createCartHelper({ transport, storage, token });

const checkout = createCheckoutFrame({ transport, apiBase, cart });
const session = await checkout.create();

session.mount('#emporly-checkout', {
    appearance: { theme: 'light' },
    onStep: (name) => console.log('Checkout step:', name),
    onComplete: (result) => {
        console.log(
            result.orderNumbers,
            result.total.amount,
            result.total.currency,
        );
    },
    onExpired: () => session.unmount(),
    onError: (error) => console.error(error.code, error.message),
    redirectOnComplete: '/orders/{number}/confirmation?token={token}',
});
```

## Shopper actions

Anything that can cost or weaken the shopper (confirming receipt, changing a subscription plan, paying an invoice, changing the password and more) never runs as a plain API call. `account.confirm()` opens the action frame, where the shopper confirms on Emporly's page, and resolves when the action is done:

```ts
import {
    EmporlyError,
    createAccountFrame,
    createCustomerSession,
    createLocalStorage,
    createTransport,
} from '@emporly/emporly-js';

const token = 'emp_pk_...';
const apiBase = 'https://{emporly-host}/api';
const storage = createLocalStorage();
const session = createCustomerSession({ storage, token });
const transport = createTransport({ token, apiBase, customerSession: session });
const account = createAccountFrame({ token, apiBase, transport, session });

try {
    const confirmed = await account.confirm('#emporly-action', {
        type: 'order.confirm_receipt',
        order_number: '{order-number}',
        appearance: { theme: 'auto' },
    });

    console.log(confirmed.type, confirmed.result);
} catch (error) {
    if (error instanceof EmporlyError && error.code === 'action_cancelled') {
        console.log('The shopper closed the frame.');
    } else {
        throw error;
    }
}
```

A completed `password.change` signs the shopper out everywhere, including your website, so the SDK clears the stored session.

## Server usage

On a server (Next.js, Remix, any Node framework), use the private token, pass the shopper's IP address so rate limits and fraud checks see the real shopper, and create one session per request so sessions never leak between shoppers.

Persist the session after every request. The SDK refreshes the access token shortly before it expires, and every refresh rotates the refresh token. A refresh token that is used twice counts as stolen, so the API revokes the shopper's whole sign-in. Keep the session in cookies and write the rotated tokens back to the response in the same request:

```ts
import {
    createCustomerSession,
    createOnlineStoreClient,
    createTransport,
    type SdkStorage,
} from '@emporly/emporly-js';

/** Your framework's cookies: read from the request, written to the response. */
export type CookieJar = {
    get(name: string): string | undefined;
    set(
        name: string,
        value: string,
        options: {
            httpOnly: boolean;
            secure: boolean;
            sameSite: 'lax';
            path: string;
            maxAge: number;
        },
    ): void;
    delete(name: string): void;
};

const SIXTY_DAYS = 60 * 60 * 24 * 60;

export function createCookieStorage(cookies: CookieJar): SdkStorage {
    return {
        get: (key) => {
            const value = cookies.get(key);

            return value === undefined ? null : decodeURIComponent(value);
        },
        set: (key, value) =>
            cookies.set(key, encodeURIComponent(value), {
                httpOnly: true,
                secure: true,
                sameSite: 'lax',
                path: '/',
                maxAge: SIXTY_DAYS,
            }),
        remove: (key) => cookies.delete(key),
    };
}

export async function loadAccount(request: {
    shopperIp: string;
    cookies: CookieJar;
}) {
    const session = createCustomerSession({
        storage: createCookieStorage(request.cookies),
        key: 'emporly_customer',
    });
    const transport = createTransport({
        token: process.env.EMPORLY_PRIVATE_TOKEN ?? '',
        apiBase: `${process.env.EMPORLY_API_BASE}/api`,
        shopperIp: request.shopperIp,
        customerSession: session,
    });
    const api = createOnlineStoreClient(transport);

    const store = await api.store.get();
    const customer = (await session.get()) ? await api.me.get() : null;

    return { store, customer };
}
```

Run this where your framework can still set cookies on the response (a middleware or a route handler). If a page can only read cookies, refresh the session earlier in the request and let the page read the stored tokens.

## Errors

A failed call rejects with an `EmporlyError`: `status`, `code`, `message`, `requestId` and field `errors`. Setup mistakes throw an `Error` whose message starts with `Emporly: ` and says what to change.

## TypeScript

The types compile with `strict` and `skipLibCheck: false`. Server code does not need the DOM lib: frame mount targets are a CSS selector or any element with `appendChild`.
