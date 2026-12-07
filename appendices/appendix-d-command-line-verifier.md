# Appendix D. The command-line verifier (script)

This is the script shown in the app’s Help page and integrity panel. Save it as `verify.mjs` and run `node verify.mjs https://walletinvent.ar.io <SIGNER>`, where `<SIGNER>` is the signer address shown in the app’s integrity panel. Read it first: it is short, uses only Node’s built-in modules, and does exactly what chapter 29 describes.

```js
// verify.mjs   usage:  node verify.mjs SITE_URL EXPECTED_SIGNER   (add --directory to ALSO check the host's file index for extra files; off by default)
import crypto from 'node:crypto';
const args = process.argv.slice(2).filter((a) => !a.startsWith('--')), noDir = !process.argv.includes('--directory');
const [site, want] = args;
const base = site.endsWith('/') ? site : site + '/';
const fail = (m) => { console.error('FAIL: ' + m); process.exit(1); };
const ABC = '123456789ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz';
const unb58 = (s, n) => { let x = 0n; for (const c of s) { const i = ABC.indexOf(c); if (i < 0) fail('malformed signature.txt'); x = x * 58n + BigInt(i); } return Buffer.from(x.toString(16).padStart(n * 2, '0'), 'hex'); };
const resolved = {};
const get = async (p) => { try { const r = await fetch(new URL(p, base), { cache: 'no-store' }); if (!r.ok) fail(p + ' -> HTTP ' + r.status); resolved[p] = r.headers.get('x-arns-resolved-id'); return Buffer.from(await r.arrayBuffer()); } catch (e) { fail(p + ': ' + e.message); } };
const sha = (b) => crypto.createHash('sha256').update(b).digest();
const [hashB58, signerB58, sigB58] = (await get('signature.txt')).toString().trim().split(':');
const sums = await get('SHA256SUMS.txt');
const hash = sha(sums);
if (!hash.equals(unb58(hashB58, 32))) fail('SHA256SUMS.txt does not match the signed hash');
const spki = Buffer.concat([Buffer.from('302a300506032b6570032100', 'hex'), unb58(signerB58, 32)]);
const key = crypto.createPublicKey({ key: spki, format: 'der', type: 'spki' });
const msg = Buffer.concat([Buffer.from('walletinvent.ar.io site hash v1:'), hash]);
if (!crypto.verify(null, msg, key, unb58(sigB58, 64))) fail('bad signature');
if (want && want !== signerB58) fail('signed by ' + signerB58 + ', not by ' + want);
let n = 0;
for (const line of sums.toString().split('\n').filter(Boolean)) {
  const [h, ...rest] = line.split('  '); const p = rest.join('  ');
  if (!sha(await get(p)).equals(Buffer.from(h, 'hex'))) fail('file differs: ' + p);
  n++;
}
console.log('OK: ' + n + ' files match the signed list; signer ' + signerB58);
// Directory check: the site's own file index (the Arweave path manifest) must list EXACTLY the signed files + signature.txt + SHA256SUMS.txt (+ the folder aliases), nothing else.
const listed = sums.toString().split('\n').filter(Boolean).map((l) => l.split('  ').slice(1).join('  '));
if (noDir) console.log('NOTE: the file index was not checked (default; add --directory to check it), so extra unsigned files on the server were NOT ruled out.');
else {
  const id = resolved['signature.txt'];
  if (!id || !/^[A-Za-z0-9_-]{43}$/.test(id)) fail('the host did not say which Arweave manifest it serves (x-arns-resolved-id), so extra files cannot be ruled out. Leave out --directory to skip this check.');
  const want2 = new Set([...listed, 'signature.txt', 'SHA256SUMS.txt']);
  for (const p of listed) if (p.endsWith('/index.html')) { want2.add(p.slice(0, -11)); want2.add(p.slice(0, -10)); }
  let m = null;
  for (const g of ['https://arweave.net', 'https://ar-io.net', base.replace(/\/$/, '')]) {
    try { const r = await fetch(g + '/raw/' + id, { cache: 'no-store' }); const j = r.ok ? await r.json() : null; if (j && j.manifest === 'arweave/paths' && j.paths) { m = j; break; } } catch { /* next gateway */ }
  }
  if (!m) fail('could not read the Arweave manifest ' + id + ' from any gateway');
  const have = Object.keys(m.paths), idOf = (p) => m.paths[p] && m.paths[p].id;
  const extra = have.filter((p) => !want2.has(p)), missing = [...want2].filter((p) => !(p in m.paths));
  if (extra.length) fail('the site contains files that are not in the signed list: ' + extra.join(', '));
  if (missing.length) fail('the site index is missing: ' + missing.join(', '));
  if (Object.keys(m).some((k) => !['manifest', 'version', 'index', 'paths', 'fallback'].includes(k))) fail('unexpected fields in the site index');
  if (!m.index || m.index.path !== 'index.html' || !m.fallback || m.fallback.id !== idOf(idOf('404.html') ? '404.html' : 'index.html')) fail('the site index has an unexpected start page or fallback');
  for (const p of have) if (!/^[A-Za-z0-9_-]{43}$/.test(idOf(p) || '')) fail('bad entry in the site index: ' + p);
  for (const p of listed) if (p.endsWith('/index.html')) for (const a of [p.slice(0, -11), p.slice(0, -10)]) if (idOf(a) !== idOf(p)) fail('folder alias points elsewhere: ' + a);
  console.log('OK: the site index (' + id + ') lists exactly the ' + listed.length + ' signed files plus signature.txt and SHA256SUMS.txt');
}
if (!want) console.log('NOTE: no EXPECTED_SIGNER given, so this only proves the site is self-consistent.');
```
