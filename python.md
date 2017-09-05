`def test(level):
    def log(func):
        def wrapper(*args):
            print 'cccc'
            return func(*args)                                                                                       
        return wrapper
    return log 

@test(level='yyy')
def aa(ee=2222):
    print 1111
aa()`
