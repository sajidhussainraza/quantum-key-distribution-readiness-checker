# Checks

## Classical channel is not authenticated

Key `authenticated_classical_channel`, severity critical, weight 20. Unauthenticated QKD classical traffic invites man-in-the-middle attacks. Fix: Authenticate the classical channel with pre-shared or PQC signatures.

## Trusted nodes are not documented

Key `trusted_nodes_documented`, severity high, weight 16. Every trusted relay sees key material; undocumented nodes hide that risk. Fix: Document every trusted node, its operator and physical controls.

## Key rate has no headroom

Key `key_rate_headroom`, severity high, weight 14. Links running near capacity starve applications when fibre conditions shift. Fix: Provision key rate at least twice peak application demand.

## No post-quantum fallback

Key `pqc_fallback`, severity high, weight 14. A cut fibre or failed QKD device must not force classical-only keys. Fix: Configure hybrid PQC key exchange as automatic fallback.

## Single fibre path

Key `fibre_path_diversity`, severity medium, weight 10. One dig-in kills key supply for every dependent service. Fix: Provide a diverse second path or store-and-forward key buffering.

## No detector side-channel review

Key `side_channel_review`, severity medium, weight 10. Detector blinding and Trojan-horse attacks break naive QKD assumptions. Fix: Require a side-channel evaluation for the deployed hardware.

## Keys not held in an HSM

Key `key_storage_hsm`, severity medium, weight 10. Delivered keys in software erase the quantum advantage. Fix: Deliver keys into an HSM or equivalent key store.

## Link distance not verified in spec

Key `distance_within_spec`, severity low, weight 6. Over-distance links silently degrade key rate and error rates. Fix: Verify span loss and distance against vendor specification.
