## **Name:** Matthew McGilvery
**Date:** June 18, 2026
**Topic:** Website Possible Secret Pattern Scan

# Possible Secret Pattern Scan

Generated: 2026-06-18T17:25:54-07:00

This is a pattern scan, not proof of exposed secrets. Review each hit manually.

## Matches
./.github/workflows/lint.yml:43:          GITHUB_TOKEN: ${{ secrets.DANGER_TOKEN }}
./package.json:19:    "@types/jsonwebtoken": "^9.0.5",
./package.json:47:    "jsonwebtoken": "^9.0.2",
./src/server/sessions.ts:3:import {sign, verify} from 'jsonwebtoken';
./src/server/sessions.ts:9:				access_token: string;
./src/server/sessions.ts:10:				refresh_token: string;
./src/server/sessions.ts:11:				token_type: string;
./src/server/sessions.ts:14:				token_type: string;
./src/server/sessions.ts:15:				access_token: string;
./src/server/sessions.ts:25:export function parseSessionJWT(token: string): SessionData | null {
./src/server/sessions.ts:27:		const result = verify(token, env.JWT_SIGNING_SECRET);
./src/server/sessions.ts:39:export function getCookieHeader(token: string) {
./src/server/sessions.ts:40:	return serialize('token', token, {
./src/server/monzo.ts:6:	client_secret: env.MONZO_CLIENT_SECRET,
./docs/maintenance/cleanup_plan.md:65:- **Step 4:** Generate a possible-secret-pattern report.
./src/server/api.ts:16:			async turnstile(token: string, ip: string | null) {
./src/server/api.ts:19:				formData.append('secret', env.TURNSTILE_SECRET_KEY);
./src/server/api.ts:20:				formData.append('response', token);
./src/pages/api/contact.ts:23:			throw new NextkitError(400, 'Invalid turnstile token, robot!');
./src/pages/monzo/dashboard/index.tsx:203:	const {token} = req.cookies;
./src/pages/monzo/dashboard/index.tsx:205:	if (typeof token !== 'string') {
./src/pages/monzo/dashboard/index.tsx:209:	const session = parseSessionJWT(token);
./src/pages/monzo/dashboard/index.tsx:215:	const monzo = new MonzoAPI(session.monzo_user_credentials.access_token);
./src/pages/api/oauth/[platform]/callback.ts:28:		const token = createSessionJWT({
./src/pages/api/oauth/[platform]/callback.ts:32:		res.setHeader('Set-Cookie', getCookieHeader(token));
