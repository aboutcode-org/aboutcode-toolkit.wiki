(Intro.)

* This directory will have the same structure as the codebase being analyzed and will contain the appropriate ``.ABOUT`` and ``.LICENSE`` files.
* Create an output folder, e.g., ``\output\``.
* After modifying the paths to conform with your platform and naming conventions, and replacing ``<API key>`` with your DejaCode API key, run this command:

```

.\about gen --fetch-license 'https://enterprise.dejacode.com/api/v2/licenses/' '<API key>' --mapping-file C:\PRODUCTNAME\about_workfiles\mapping.config --license-notice-text-location=C:\PRODUCTNAME\about_workfiles\ C:\PRODUCTNAME\about_workfiles\PRODUCTNAME.csv C:\PRODUCTNAME\output\
```

----

Next Steps
----------

You're now ready to generate attribution and license reference files.  For guidance, see:

* How To: `Generate the License Reference using about_files.zip as input`_

.. _Generate the License Reference using about_files.zip as input: https://github.com/nexB/aboutcode-toolkit/wiki/How-To:-Generate-the-License-Reference-using-about_files.zip-as-input

* How To: `Generate attribution for the product using about_files.zip as input`_

.. _Generate attribution for the product using about_files.zip as input: https://github.com/nexB/aboutcode-toolkit/wiki/How-To:-Generate-attribution-for-the-product-using-about_files.zip-as-input

* How To: `Generate plain-text attribution`_

.. _Generate plain-text attribution: https://github.com/nexB/aboutcode-toolkit/wiki/How-To:-Generate-plain-text-attribution