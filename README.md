Proprietary files for LineageOS 16.0 on the Samsung Galaxy Grand Prime VE LTE (SM-G531F).

* telephony (libsec-ril, at_router, at_distributor, diag, ...): stock firmware G531FXXU1APG2
* camera HAL (`camera.mrvl.so`, installed as `camera.stock.so`), camera engine and face detection: one stock SM-G531F dump
* everything else: the set of the SM-G361F Android 9 port; these files are identical in the SM-G531F firmware,
  except `libagps_hal.so`, which carries a one-constant patch for the GPS week rollover
