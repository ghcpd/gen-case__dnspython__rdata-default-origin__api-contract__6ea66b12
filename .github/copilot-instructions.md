# Workflow

The environment variable `DEPS_IMAGE` contains the Docker image with all dependencies pre-installed.
**All project code and tests MUST run inside this container:**

```bash
docker run --rm -v "$(pwd):/repo" -w /repo "$DEPS_IMAGE" python3 -m pytest tests/test_generate.py::GenerateTestCase::testGenerate1 tests/test_generate.py::GenerateTestCase::testGenerate2 tests/test_generate.py::GenerateTestCase::testGenerate3 tests/test_generate.py::GenerateTestCase::testGenerate4 tests/test_generate.py::GenerateTestCase::testGenerate6 tests/test_generate.py::GenerateTestCase::testGenerate7 tests/test_generate.py::GenerateTestCase::testGenerate8 tests/test_generate.py::GenerateTestCase::testIterateAllRdatas2 tests/test_generate.py::GenerateTestCase::testIterateAllRdatas3 tests/test_rdata.py::RdataTestCase::test_covered_repr tests/test_rdata.py::RdataTestCase::test_relative_vs_absolute_compare_strict tests/test_rdata.py::RdataTestCase::test_relative_vs_absolute_compare_unstrict tests/test_rdata.py::RdataTestCase::test_relative_vs_relative_compare_strict tests/test_rdata.py::RdataTestCase::test_unicode_idna2003_in_rdata tests/test_rdata.py::RdataTestCase::test_unicode_idna2008_in_rdata tests/test_svcb.py::SVCBTestCase::test_svcb_wire tests/test_transaction.py::test_zone_basic[Zone0] tests/test_transaction.py::test_zone_basic[Zone1] tests/test_transaction.py::test_zone_transaction_layer[Zone0] tests/test_transaction.py::test_zone_transaction_layer[Zone1] tests/test_zone.py::ZoneTestCase::testIterateAllRdatas tests/test_zone.py::ZoneTestCase::testNodeGetSetDel tests/test_zone.py::ZoneTestCase::testReplaceRdataset1 tests/test_zone.py::ZoneTestCase::testReplaceRdataset2 -xvs
```

Do NOT `pip install` on the host — the container already has everything.
Make sure all tests passed after making changes.
