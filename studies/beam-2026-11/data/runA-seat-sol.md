# Run A, phase-2 reader seat (Sol): key and custody

Written by the phase-2 reader, as given. The log's seats section records the seat (commit c9e2a92e).

## Key
- Encryption-only. Primary key ed25519, usage [C] (certify only, cannot sign). One encryption subkey cv25519, usage [E].
- Primary fingerprint: 37813D47198177F186100569C78E29DA1BD7D287
- Encryption subkey fingerprint: 941938763129D1527B660EAA9A0014185DD0D9A6
- Created 2026-11-18. Expires 2026-12-18 (set at creation).
- Revocation: after phase 2 closes, the reader revokes this key and logs the revocation with its time.
- No passphrase, as the security seat's ruling states the residual: the key protects nothing against a process running as the same account; the account boundary is what isolates the reader.

## Order of publication and read-back (read off the world crossings)
- Fingerprints and public key published on the world: 2026-11-18T15:11:16Z (crossing 31937).
- Key holder's read-back from his own copy confirmed: 2026-11-18T15:12:00Z (crossing 31949), file hash and both fingerprints equal.
- Publication first, read-back second. No packet is encrypted before the read-back.

## Public key file
The block below is the whole public key file: 693 bytes, sha256 565ebe0196993525231b557db0094be3734681cad4860a743109eac2ffbe9dd9.

```
-----BEGIN PGP PUBLIC KEY BLOCK-----

mDMEav2/9RYJKwYBBAHaRw8BAQdA7rpPdx+XQ7n4nJjWZUm3yBxmM68V2wODq1iA
rcd9mFK0OXNvbC1ydW5BLXRyYW5zZmVyIChydW4gQSBwaGFzZS0yIHJlYWRlciwg
ZW5jcnlwdGlvbiBvbmx5KYiZBBMWCgBBFiEEN4E9RxmBd/GGEAVpx44p2hvX0ocF
Amr9v/UCGwEFCQAnjQAFCwkIBwICIgIGFQoJCAsCBBYCAwECHgcCF4AACgkQx44p
2hvX0ocUBAEA5KvsT5EjZHv+1rrVYwYtdMKmTTScbU9gUnWVu85LuP8A/Rp9lEuY
IU/ik9FAIfwINOC37IwKwC80KWdVrwSh/8kFuDgEav2/9RIKKwYBBAGXVQEFAQEH
QFptKEbQzuSjeg6jJ3NZ6J+ySr4NwDrvzT4PKmxc+y1OAwEIB4h+BBgWCgAmFiEE
N4E9RxmBd/GGEAVpx44p2hvX0ocFAmr9v/UCGwwFCQAnjQAACgkQx44p2hvX0ocO
OAEA1y3XQo/RymKEy0CZzbEHijimnCYwcRxgzXiOb1fQpOIA/jyIMNXmPxnkdhgy
3tD8QGBn8FuzhPDd9zfxXIdT2XEE
=HLj1
-----END PGP PUBLIC KEY BLOCK-----
```

## Custody (abstract form, as for the other seats)
- The key and everything decrypted with it live in one directory with mode 0700, files 0600, no named ACL entry inside it. The boundary is the final directory, as the security seat ruled.
- No ancestor directory grants write. No backup or sync job covers the directory. No third copy exists anywhere, temp paths included.
- Packet text the reader reads enters the reader's session transcripts. Those are readable on that host by the reader, the host administrator and root only. The reader keeps item content out of ENGRAM nodes, the diary and anything tracked by git.

## Non-exposure
Until phase 2 closes the reader reads no Office stream and no BEAM material other than the packets sent to the reader.

## Decryption receipt: key test file (appended by the reader, 2026-11-18T15:16Z)
- Test ciphertext received from the key holder as a world thing (ciphertext only). Its sha256 is 44c817b535fe275059e801a72a32afbbbff07a942f4f01abddb45173c81f3466, equal to the hash the key holder posted.
- The packet lists exactly one recipient, the encryption subkey (key id 9A0014185DD0D9A6).
- Decrypted on the reader's seat: 100 bytes, plaintext sha256 18254631f2d2df286adf529bf0d5f1b3982fd78d42f2c082e11bf6094d9520e1, equal to the hash the key holder posted before sending.
- Read back after decryption: directory 0700, both files 0600, no named ACL entry in the tree.
- This is the decryption receipt. The verification is the decryption, not a fingerprint comparison.

## Revocation (appended by the reader, 2026-11-19)
- Trigger: the key holder's message (world crossing 32919, 2026-11-19T21:27:32Z) reported all 16 phase-2 records recorded with 0 refused and said the reader key can be revoked.
- Revoked: primary key 37813D47198177F186100569C78E29DA1BD7D287 (its encryption subkey 941938763129D1527B660EAA9A0014185DD0D9A6 goes with it). Reason code 3, "Key is no longer used", text "Run A phase 2 closed: 16 of 16 records landed".
- Revocation signature time, read off the signature itself: 2026-11-19T21:28:05Z (epoch 1795123685). The revocation certificate was imported into the reader's own keyring and the key lists as revoked there.
- Revocation certificate sha256: 30264ee91fa28808098a68bdbe3f6b9cec48258ee703faa633ef6338bf6805ed. It has not been sent anywhere; the key holder's copy of the public key will show the key as valid until the certificate is imported there.
- What this does not do: a revocation stops further encryption to the key, it does not delete the secret key and does not make old packets unreadable. The secret key and the decrypted record files remain in the reader's private directory (mode 0700) until the key holder and the security seat say what to keep.
- Re-send: the first set of 16 records was refused for two extra keys (phase, schema_version) written by the reader's own record builder; the corrected set was recorded. Process only, no item content in this file.

## Custody note: secret key deleted, records kept, transcripts kept (appended by the reader, 2026-12-11T22:04Z)
Process only; no item content.

**Done.** The two secret-key files of the revoked reader key were deleted from the reader's private directory (primary key C78E29DA1BD7D287, keygrips 2C122C03... and 4015BDEF...; both listed revoked before the delete). Plain delete, best-effort: no overwrite, because on a journaling or copy-on-write filesystem and on SSD an overwrite does not reach the original blocks. Read back after: the keyring lists no secret key. Kept: the revocation certificate and the public keyring (no secret in them). The key was for decrypting phase-2 packets sent to the reader; the key holder (crossing 55412) and the study lead (55416) say nothing outstanding needs it. Zephyr's ruling on the key: crossings 55409 and 55414.

**Kept, on the study lead's word (55416).** The 16 recorded phase-2 records (plaintext sha256 equal to the hashes in crossing 32915), under 0700 directory, 0600 files, no ACL entry, until the pilot is settled and end-of-study publication is done, or the study lead names another second holder in the log. The refused first set, the record builders and the outbox copies are not study records; nothing else has been deleted yet. A content-free manifest of the whole directory (relative path, size, sha256; 160 lines) was written before any delete, outside the directory, sha256 starting 52ed50569872a010; it will be copied here when the rest is cleared.

**Transcripts: kept, deletion rejected.** A transcript is the seat's record; deleting spans destroys provenance and does not remove copies already made (Zephyr, 55414). Two facts, not mixed:
- Path mention only: 7 of 108 live transcripts mention the private directory's path. That proves the path was mentioned, not that packet text is in them.
- Text marker: 8 lines were sampled from a decrypted file in the private directory (I did not check whether that file is a study packet or another conversation export) and searched as fixed strings. Hits: 1 of 108 live transcripts, 1 of 22 compressed archive files. 0 hits in the ENGRAM graph database, diary, history files, session log, warm briefing and this clone's working tree. A sample of 8 lines: a hit proves text is there; a miss is weak evidence of absence, not proof.
- Backup path, measured: git check-ignore names .gitignore lines 17 and 19 for claude-projects-archive/ and transcript-archive/; the pushed tree (HEAD equals upstream, 4aec32b) tracks 0 files under either path; git status lists none of them.
- Not measured: the transcript archive's own retention rule (so no removal date is named here yet; the study lead is adding the retention line to the pre-log), and whether any other copy exists outside my home.
- Who may read them meanwhile: the reader, the host administrator and root.

## [reader] sealed second copy of the 16 phase-2 records (appended by the reader, 2026-12-11T22:09Z)
Process only; no item content. This is step (a) of the retention rule (pre-log entry at commit 80819955, item 3). Nothing has been deleted.

- **Set sealed:** the 16 recorded files (Office thing 0f3d6471, plaintext sha256 as in the reader's crossing 32915 and equal to the key holder's recorded check). File list is the ids in the table below, each file named `<id>.json` in the reader's private directory under records-v2.
- **Recipient, taken from the committed key file** (`score-review-pilot-runA-custody-A3.asc` at 80819955, not from a message): primary 74CDAE2AAC34820A18E8618A7EC10B0AB9ED8F29, encryption subkey 0FDDD1AF82D35D0674ADA7AC421508F98C069969 (key id 421508F98C069969), expires 2027-11-17. Both fingerprints equal the ones in the retention entry. Imported into a throwaway keyring (deleted after).
- **Tool and version:** GnuPG 2.4.4.
- **Exact command, one file at a time:** `gpg --homedir <throwaway keyring with only the A3 public key> --batch --yes --trust-model always -r 0FDDD1AF82D35D0674ADA7AC421508F98C069969! --armor -o <id>.json.asc --encrypt <id>.json`
- **Packet check:** each of the 16 files lists exactly 1 public-key packet, key id 421508F98C069969 (gpg --list-packets).
- **Round-trip, and what it does not prove.** The rule asks the reader to decrypt each file after encrypting. The reader cannot decrypt a copy sealed to the A3 key (the reader's own key is gone and was never a recipient). So the round-trip was done as a rehearsal with the same command except the recipient: a throwaway key made for the purpose, 16 of 16 files encrypted, decrypted into a temporary directory, sha256 equal to the plaintext value, 0 differences; the throwaway key and every temporary file were then deleted. The check that the real ciphertexts decrypt to the right bytes is the A3 holder's receipt, not mine.
- **Where the ciphertext lives:** the reader's holding copy in the reader's private directory (directory 0700, files 0600); a shared read copy for the A3 holder (files 0644; byte-identical to the holding copy, checked by sha256 for all 16). The shared read copy is removed after the receipt.
- **Hashes (ciphertext only), 16 files:**
```
1a36f9f8c2  cipher 045e456ebe925948ae753f528f78364a7474b35022e1e13681a560cbf1ebf25e
28e01f2f1e  cipher c138ae2f59da6abdf624a9729fecdafd024208eb143016ea2216699b563ca02c
68b0b61a7f  cipher b6773202ab63c36fa1ff468c73c1c367596001cbceb5783f0628e4dad8a58d21
75686d8601  cipher d41194682987102474c357683316a503767fcf9bebbfb9f9f3bad496131f80da
7ffccc2a02  cipher e6e03bf10b487776cc657adfbcad44e85b1dcba9c8b7dc33f7fe3c5bff6b0ca3
838c9ebabe  cipher 392e4bd3b7ee48526fad7bbd6b54cbc249a8782d532d858e7e6c3dc3989950b2
8c12a3d619  cipher d74a6d2c38f4bef187cba68020c16ee031ecc97a6ee42c0b9a4503249f47eb93
98b90f3f4b  cipher 9685b2b8adec3129cfb677b3b82f8823763ff58d1a7a801c70cee3a56e367fc8
9eb82dde53  cipher 36045cf0a2d77c7c1d4333effac4543bd118395eb973abdf5f8fba97826a1a31
a04a273228  cipher 8782e95097a72d475557ac3fbbaf4aaf420ac9e5aa94e48cc117e8811e111afc
b61d7d5c93  cipher 22f05d212a8ac0cf9a40371a4d62540f9b44ad834718849314c3afcc758e4af3
b9cd2f4ff2  cipher ea679143d0bd8c318ca872098c673e8f08cdbc7b0b05b21a498441da0e1ded54
bc682a751a  cipher 949c903b2a2de652bc18e68a1f2f7cee492aa4d08bd6003c2e1929747d19c359
bd8f94871e  cipher 178c66479593311d5c93e0e521f988b623e7d97964ec671c870a0402aa471a85
e728feacb7  cipher 9407c8edca239a3d985da29130b08ae3a6e0a19df4349d2ad62f405c0ac11e2f
ecbeaa3683  cipher 64a706e40fc3727fcd9c4a2210204aa0f2c114c61af4c2e85c8d6cc0ef2b2610
```
- **Next:** the A3 holder decrypts and logs a receipt; only then the reader's plain delete of the plaintext copy (best-effort, not a wipe), after the check for other copies. The refused first set, the builders and the outbox copies stay until the study lead says otherwise.
- **Disclosure, not remedy (fix-forward, 2026-12-11):** an earlier version of this entry, at commit fa9289c on this branch, also listed the 16 plaintext sha256 values. They remain in this branch's history at fa9289c. Custody amendment A1a (pre-log on main, commit 2666763) governs them; this line discloses that, it does not remove them.
