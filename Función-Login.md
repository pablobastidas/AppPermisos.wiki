create or replace 
function LoginEscritorio(nrut in varchar2, pass in varchar2)
  return number
  is nrol number;
begin
  select id_rol into nrol from funcionario where rut = nrut and password = pass;
  
  if nrol > 0 then
      return nrol;
  else
      nrol := 0;
      return nrol;
  end if;
end;