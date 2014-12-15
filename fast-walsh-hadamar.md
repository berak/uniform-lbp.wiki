```
had2(in, out)
{
	out(0) = in(0) + in(1)
	out(2) = in(2) + in(3)
	out(4) = in(4) + in(5)
	out(6) = in(6) + in(7)

	out(1) = in(0) - in(1)
	out(3) = in(2) - in(3)
	out(5) = in(4) - in(5)
	out(7) = in(6) - in(7)
}

had4(in, out)
{
	out(0) = in(0) + in(2)
	out(1) = in(1) + in(3)
	out(4) = in(4) + in(6)
	out(5) = in(5) + in(7)

	out(2) = in(0) - in(2)
	out(3) = in(1) - in(3)
	out(6) = in(4) - in(6)
	out(7) = in(5) - in(7)
}

had8(in, out)
{
	out(0) = in(0) + in(4)
	out(1) = in(1) + in(5)
	out(2) = in(2) + in(6)
	out(3) = in(3) + in(7)

	out(4) = in(0) - in(4)
	out(5) = in(1) - in(5)
	out(6) = in(2) - in(6)
	out(7) = in(3) - in(7)	
}

0 1 2 3
4 5 6 7

0 1 4 5
2 3 6 7

0 2 4 6
1 3 5 7

had(n,in,out)
{
    h=n/2;
    for(int i=0;i<h;i++)
    {
        out(i)   = in(i) + in(h);
        out(i+h) = in(i) - in(i+h);
    }
}

```