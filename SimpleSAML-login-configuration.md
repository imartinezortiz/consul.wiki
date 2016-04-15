## Configuring consul
Consul can be easily configured to work with a SimpleSAMLphp installation: you just need to configure the SAML parameters within the config/secrets.yml file:
* **saml_issuer**: The name which consul will use when sending requests to the SSO.
* **saml_idp_cert_fingerprint**: A formatted sha1-fingerprint of the SSO's certificate. For example: _37:02:39:8F:00:21:46:20:DE:81:AB:21:F2:EA:B8:32:81:8C:F4:10_.
* **saml_idp_sso_target_url**: The SSO's login URL. For example: _http://your_simplesaml_installation/saml2/idp/SSOService.php_

Both the certificate and the login URL can be found inside SimpleSAMLphp's metadata page (at http://your_simplesaml_installation/saml2/idp/metadata.php). You will probably need to use an external tool to get the certificate's fingerprint.

## Adding the Service Provider to SimpleSAMLphp
To add consul as a SP, you need to add some metadata to the providers file of your SimpleSAML installation (metadata/saml20-sp-remote.php):

    $metadata['consul'] = array('AssertionConsumerService' => 'http://your_consul_installation/users/auth/saml/callback');
Note: in this example, we are using _consul_ as the issuer's name.

## Enabling the SAML login button
By default, SAML login is already enabled as a login option. You change this in consul's administration panel or by editing the **feature.saml_login** parameter in the seeds.rb file (changing the latter may break tests, however).