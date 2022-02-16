Describe perl GetPhone here.

```

\#!/usr/bin/perl

#use strict;

use SOAP::Lite;
use Data::Dumper;

$ENV{PERL_LWP_SSL_VERIFY_HOSTNAME}=0;

#SOAP::Lite->import(+trace);

BEGIN {  
   package MyDeserializer;  
   @MyDeserializer::ISA = 'SOAP::Deserializer';  
  
   sub typecast {  
      my( $self, $val, $name, $attrs, $children, $type ) = @_;  
      if( $type && $type =~ m@http://schemas.cisco.com/ast/soap/@) {  
         return $val;  
      }  
      return undef;  
   };  
}  

sub SOAP::Transport::HTTP::Client::get_basic_credentials { 
    return 'adminuser' => 'password';
  }

my $soap = SOAP::Lite->new( proxy => 'https://cucmpublisher:8443/axl/' );


$soap->deserializer( MyDeserializer->new );
$soap->readable( 1 ) ;
$soap->on_action( sub { join ' ', 'CUCM:DB ver=8.0', $_[1] } ) ;
$soap->ns("http://www.cisco.com/AXL/API/8.0");


my $getphoneReq = SOAP::Data->name("name" => 'SEPABCDEFABC001' ) ;

my $som = $soap->call( 'getPhone', $getphoneReq ) ; 

die $som->faultstring if ($som->fault);

print "Got through!\n";

print Dumper($som->result);

```
