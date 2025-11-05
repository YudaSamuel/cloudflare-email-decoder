# Cloudflare Email Decoder

A simple JavaScript function that decodes Cloudflare’s email protection (email-protection) encrypted `data-cfemail` or hex strings and returns the real email address. Works in both browser and Node.js environments.

## Usage

```js
function decoder(hex) {
  if (!hex || typeof hex !== 'string' || hex.length < 2) return '';
  const h = hex.replace(/^0x/i, '');
  const key = parseInt(h.substr(0, 2), 16);
  if (Number.isNaN(key)) return '';

  let out = '';
  for (let i = 2; i < h.length; i += 2) {
    const byte = parseInt(h.substr(i, 2), 16);
    if (Number.isNaN(byte)) continue;
    out += String.fromCharCode(byte ^ key);
  }

  try {
    out = decodeURIComponent(escape(out));
  } catch (e) {}
  return out;
}
console.log(decoder("583b37362c393b2c18212d3c39763c3d2e"));
// Output: contact@yuda.dev
```
