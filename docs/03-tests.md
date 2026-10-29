# 03 Tests

[← Back to README](../README.md)

| Test | Pass when |
|---|---|
| Who-Is / I-Am | YABE discovers the device |
| ReadProperty | Every object's Present_Value, Units and Status_Flags read correctly |
| COV subscription | Updates arrive when values change by more than the increment |
| Stale source | Status_Flags shows fault within 10 min of the source going unavailable |
| Third-party client | Trend IQ411 or Niagara reads a point ⟨later⟩ |
