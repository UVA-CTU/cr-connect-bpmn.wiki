You can write basic expressions in Decision Tables and at Exclusive gateways.  Here are are few examples:

## string length
Returns the length of a string.  
Example: 
``string length('abcd')
4



"string length('abcd')",4,{}),
                 ("contains('abcXYZdef','XYZ')",True,{}),
                 ("list  contains(x,'b')",True,{'x':['a','b','c']}),
                 ("list  contains(x,'z')", False,{'x':['a','b','c']}),
                 #("list contains(['a','b','c'],'b')",True,{}), # fails due to parse error
                 ("all ([True,True,True])", True, {}),
                 ("all ([True,False,True])", False, {}),
                 ("any ([False,False,False])", False, {}),
                 ("any ([True,False,True])", True, {}),
                 ("concatenate(a,b,c)",['a','b','c'],{'a':['a'],
                                                      'b': ['b'],
                                                      'c': ['c'],
                                                      }),
                 ("append(a,'c')",['a','b','c'],{'a':['a','b']}),
                 ("now()",FeelInterval(datetime.datetime.now()-datetime.timedelta(seconds = 1),
                                       datetime.datetime.now() + datetime.timedelta(seconds=1)),
                  {}),
                 ("day of week('2020-05-07')",4,{}),
                 ("day of week(a)",0,{'a':datetime.datetime(2020,5,3)}),
                 ("list contains(a.b,'x')", True, {'a': {'b': ['a', 'x']}}), #combo
                 ("list contains(a.b,'c')", False, {'a': {'b': ['a', 'x']}}),
                 ("list contains(a.keys(),'b')", True, {'a': {'b': ['a', 'x']}}),
                 ("list contains(a.keys(),'c')", False, {'a': {'b': ['a', 'x']}}),
                 ] 